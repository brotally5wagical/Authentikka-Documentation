[zenchef_restaurant_id_capture.md](https://github.com/user-attachments/files/36760096/zenchef_restaurant_id_capture.md)
# Zenchef `restaurant_id` capture on authentikka.de

Documentation of the GTM workaround that captures the Zenchef `restaurant_id` on authentikka.de and attaches it to booking events, for both the multivenue widget and the per-venue popups.

## 1. Problem

Zenchef's booking widget runs in an iframe from `bookings.zenchef.com`. The iframe and authentikka.de are cross-origin, so each has its own `dataLayer`:

| | bookings.zenchef.com (iframe) | authentikka.de (parent page) |
|---|---|---|
| dataLayer | Zenchef's own container | Our container (`G-Q3WSLC1HVB`) |
| `restaurant_id` | Yes (e.g. `376045`, plus name, location, pax, date, page) | Not on `zcf-bookings-choose_slot` |
| Example event | `gtm.load` on `bookingwidget/1/results` | `zcf-bookings-choose_slot` |
| Payload | Page-level variables | `time`, `date`, `shift_name`, `sdk_widget_source: "bookings_iframe"` |

Our GTM container cannot read the iframe's dataLayer. The parent only receives what Zenchef's SDK forwards via `postMessage`, and the slot-choice event does not include the venue.

## 2. Venue IDs

| Venue | `restaurant_id` |
|---|---|
| Authentikka Winterhude | 376045 |
| Authentikka Mitte | 376046 |
| Authentikka Schanze | 376052 |

## 3. What the parent page can see

Found by logging every message from `bookings.zenchef.com`:

```js
window.addEventListener('message', function (e) {
  if (e.origin.indexOf('zenchef.com') === -1) return;
  console.log('[ZCF msg]', e.origin, JSON.stringify(e.data));
});
```

Message types observed:

- `page-width`, `height`: layout noise.
- `zcf-bookings-navigated`: `data.page` (e.g. `bookingwidget/1/results`) and `data.title` (e.g. `"Authentikka Mitte - Online-Reservierung"`). The venue name is in the title.
- `zcf-bookings-view_item_list`: `data.ecommerce.restaurant_id` (e.g. `"376046"`) and `items[].affiliation` (venue name).

### Findings

1. **Multivenue widget.** The iframe src is `https://bookings.zenchef.com/multivenue/opid_5PVQ4EHM?...`. This is the operator ID, not a venue, and it does not change when a venue is picked. It cannot be used.
2. **`view_item_list` is not sent for every venue.** It carries `item_list_id: "highlighted_experiences"` ("Empfohlen für Sie"). Winterhude never sent it, probably because it has no highlighted experiences configured (inferred from the logs, not confirmed). A listener that relies only on this event leaves a stale ID from the previous venue, so Winterhude bookings were attributed to Mitte or Schanze.
3. **Homepage popups.** Each venue's "Reservieren" button opens a `.c-popup` that contains its own iframe, e.g.:
   `https://bookings.zenchef.com/form?sdk=0&withCloseButton=0&rid=376045&showCollapsed=0`
   The `rid` in the src is the venue ID. The popup gets the class `c-popup--active` when open. These iframes are all loaded in the background, so their messages cannot be trusted to identify the active venue.
4. **`sdk=0` on popup iframes** means Zenchef's SDK is disabled for them. Whether events such as `zcf-bookings-choose_slot` reach the parent's dataLayer for popup bookings is unverified (see section 7).

## 4. Solution

A single Custom HTML tag with three sources, in order of authority:

| Source | Trigger | `zcf_restaurant_source` |
|---|---|---|
| ID in a widget message | `restaurant_id` in `view_item_list` | `message` |
| Venue name in page title | `zcf-bookings-navigated`, name mapped to ID | `title` |
| Popup iframe `rid` | `.c-popup` gains `c-popup--active` | `popup` |

Behaviour:

- **No stale values.** An unknown venue title sets the ID to `undefined` instead of keeping the previous one. The exception is while a popup is open: the popup's venue is kept.
- **Popup close.** When the active popup closes, the value is cleared (`popup-closed`).
- **Persistence.** Each change pushes `zcf_restaurant_captured` to the dataLayer. GTM keeps pushed values in its data model for the page view, so a Data Layer Variable resolves on later events (slot choice, confirmation) without extra work. The ID is also written to `sessionStorage` as `zcf_restaurant_id`.
- **Dedupe.** The repeated `view_item_list` messages (visible five times in one console session) do not produce repeated pushes.
- **Popup `rid` is read from the iframe src, not from messages.** Reading it from messages would let the last background iframe to talk overwrite the ID.

## 5. The tag

GTM → Tags → New → Custom HTML. Trigger: All Pages (or Initialization, subject to cookie-consent setup; the site uses Borlabs).

```html
<script>
(function () {
  if (window.__zcfRidListener) return;
  window.__zcfRidListener = true;

  var VENUES = {
    'authentikka winterhude': '376045',
    'authentikka mitte':      '376046',
    'authentikka schanze':    '376052'
  };
  var ID_TO_NAME = {};
  Object.keys(VENUES).forEach(function (k) {
    var n = k.replace(/\b\w/g, function (c) { return c.toUpperCase(); });
    ID_TO_NAME[VENUES[k]] = n;
  });
  var cur = { id: undefined, name: undefined, src: undefined };

  function set(id, name, src) {
    if (id === cur.id && name === cur.name) { cur.src = src; return; }
    cur = { id: id, name: name, src: src };
    try { sessionStorage.setItem('zcf_restaurant_id', id || ''); } catch (x) {}
    window.dataLayer = window.dataLayer || [];
    window.dataLayer.push({
      event: 'zcf_restaurant_captured',
      zcf_restaurant_id: id,
      zcf_restaurant_name: name,
      zcf_restaurant_source: src
    });
  }

  // --- 1) Multivenue widget messages ---
  window.addEventListener('message', function (e) {
    if (e.origin.indexOf('bookings.zenchef.com') === -1) return;
    var m = e.data || {}, d = m.data || {};

    var id = d.restaurant_id || (d.ecommerce && d.ecommerce.restaurant_id);
    if (id) {
      var name = (d.ecommerce && d.ecommerce.items && d.ecommerce.items[0] &&
                  d.ecommerce.items[0].affiliation) || ID_TO_NAME[String(id)] || cur.name;
      set(String(id), name, 'message');
      return;
    }

    if (m.type === 'zcf-bookings-navigated' && d.title) {
      var n = String(d.title).split(' - ')[0].trim();
      var known = VENUES[n.toLowerCase()];
      if (known) { set(known, n, 'title'); return; }
      if (cur.src === 'popup') return;       // popup is open: keep its venue
      set(undefined, n, 'title');
    }
  });

  // --- 2) Per-venue popups on the page (iframe src carries rid) ---
  function popupRid(popup) {
    var f = popup.querySelector('iframe[src*="bookings.zenchef.com"]');
    if (!f) return null;
    try { return new URL(f.src).searchParams.get('rid'); } catch (x) { return null; }
  }

  function onPopupChange(popup) {
    var rid = popupRid(popup);
    if (!rid) return;                         // not a Zenchef popup
    if (popup.classList.contains('c-popup--active')) {
      set(rid, ID_TO_NAME[rid], 'popup');
    } else if (cur.src === 'popup' && cur.id === rid) {
      set(undefined, undefined, 'popup-closed');
    }
  }

  function startObserver() {
    new MutationObserver(function (muts) {
      muts.forEach(function (mu) {
        var t = mu.target;
        if (t.classList && t.classList.contains('c-popup')) onPopupChange(t);
      });
    }).observe(document.body, { attributes: true, attributeFilter: ['class'], subtree: true });
  }
  if (document.body) startObserver();
  else document.addEventListener('DOMContentLoaded', startObserver);
})();
</script>
```

When adding a new venue, add it to `VENUES`.

## 6. GTM and GA4 setup

1. Create Data Layer Variables: `zcf_restaurant_id`, `zcf_restaurant_name` (optionally `zcf_restaurant_source` for debugging).
2. Add `restaurant_id` and `restaurant_name` as event parameters on the GA4 tag(s) for the `zcf-bookings-*` events, especially `choose_slot` and the final confirmation event.
3. Register both as event-scoped custom dimensions in GA4.

## 7. Verification checklist (Tag Assistant / Preview)

- [ ] **Multivenue, Winterhude:** `zcf_restaurant_captured` fires with `376045` (source `title`), and the value holds through slot choice and confirmation.
- [ ] **Multivenue, Mitte and Schanze:** ID `376046` / `376052` (source `message`, `view_item_list`).
- [ ] **Switching venues** (Mitte → "Unsere anderen Standorte" → Winterhude): ID updates to `376045`, not `376046`.
- [ ] **Homepage popups, all three venues:** opening the popup fires `zcf_restaurant_captured` with source `popup`, and the iframe `rid` matches the table in section 2. Mitte and Schanze popup `rid`s were assumed to match the multivenue IDs and are not yet verified.
- [ ] **Popup close:** a `popup-closed` event with an undefined ID.
- [ ] **Venue-list screen** (before a venue is picked): the ID is `undefined`.
- [ ] **The Winterhude title** in `zcf-bookings-navigated` reads exactly "Authentikka Winterhude - …". Adjust the `VENUES` keys if not.
- [ ] **Confirmation event:** it carries `zcf_restaurant_id`. Its exact name (e.g. `zcf-bookings-purchase` or `…-confirmed`) was not captured yet.

## 8. Open issues and caveats

- **Popup events may not reach the dataLayer.** Popup iframes use `sdk=0`. Check whether `zcf-bookings-choose_slot` and the confirmation event appear in authentikka.de's dataLayer for popup bookings. If they do not, the ID has nothing to attach to on that path and a different conversion signal is needed.
- **Entry via the nav "Reservieren" dropdown and the floating "Einen Tisch reservieren" button** is not covered by the popup logic. It falls back to message/title.
- **Stale value risk** if a new venue is added without extending `VENUES`: its title would not map and its ID would be cleared (never stale), but it would also not be captured.
- **Root fix:** ask Zenchef to include `restaurant_id` / `restaurant_name` in the SDK events forwarded to the parent (e.g. `choose_slot`, confirmation). That would make this workaround unnecessary.
