[GDPR-compliant website analytics.md](https://github.com/user-attachments/files/36762059/GDPR-compliant.website.analytics.md)
# GDPR-compliant website analytics setup for authentikka.de

Dec 23, 2026 · @Varun

## Summary and status

Google Tag Manager (GTM) and GA4 now stay completely off until a visitor accepts Statistics in Borlabs Cookie. This was confirmed in browser tests on 18 December 2026.

**Confirmed working**

- With no choice made, the Network tab shows no `GTM-TD8R4DL2` request and no Google request at all.
- After accepting Statistics, `gtm.js` loads once from Google and GA4 `collect` requests follow, all started by `gtm.js`.
- Statistics only gives `gcs=G101` (analytics granted, ads denied). Accept all gives `gcs=G111`.
- Rejecting sends no Google requests.
- Tag Assistant shows `ad_storage`, `ad_user_data` and `ad_personalization` denied after Statistics only.

**Not yet confirmed**

- GA4 admin settings, GTM trigger and tag consent conditions, and the Borlabs consent reset for existing visitors.
- The Zenchef booking widget still contacts Zenchef and AWS WAF servers before consent. This is the largest open gap.
- Double tracking: five `collect` requests appeared after accepting, and their payloads have not been compared.

Not legal advice. Have a data protection lawyer review the final setup, especially because the Hamburg data protection authority wrote to Authentikka on 5 October 2026.

## How the setup works

This is “basic” Consent Mode: Google’s code does not load until the visitor accepts, so nothing is sent to Google before that.

1. The page loads. Borlabs sets all seven Consent Mode types to denied (for returning visitors it merges in the choice stored in the `borlabs-cookie-gcs` cookie).
2. GTM is held back because its Borlabs service sits in the Statistics group and is not cached locally.
3. The visitor accepts Statistics. Borlabs updates consent (`analytics_storage` granted, ad types stay denied), sends its opt-in events and loads GTM from Google.
4. GTM runs the container and the Google tag sends GA4 events to the EU endpoint `region1.google-analytics.com`.
5. If the visitor rejects or later withdraws consent, nothing loads on later page views.

| Visitor state | What loads | Signal in `collect` requests |
| --- | --- | --- |
| No choice yet | Nothing from Google | none |
| Reject | Nothing from Google | none |
| Statistics only | GTM and GA4, analytics only | `gcs=G101`, `npa=1` |
| Accept all | GTM and GA4, ads signals granted | `gcs=G111`, `npa=0` |

Borlabs’ own guide describes a different option, loading a local GTM copy before consent. It is not used here, because that lets the container run before any choice.

## Borlabs Cookie settings

**Google Tag Manager service**

| Setting | Value | Status |
| --- | --- | --- |
| Service group | Statistics, not Essential | Confirmed in the live config on 18 Dec |
| GTM lokal zwischenspeichern (store GTM locally) | Off | Confirmed: GTM loads from `googletagmanager.com`, not the local copy |
| Priorisieren (prioritize) | Off | Seen in your settings screenshot |
| Code-Ausführung deaktivieren (disable code execution) | Off on this service | Seen in your settings screenshot |
| Enable Consent Mode | On | Seen in your settings screenshot |
| Ad Storage, Ad User Data, Ad Personalization | Marketing | Seen in your settings screenshot |
| Analytics Storage | Statistics | Not on the screenshot; Tag Assistant shows it granted after accepting Statistics |
| Personalization Storage | Marketing | Recommended; Statistics only currently also grants it |
| Functionality Storage, Security Storage | Essential (optional) | Recommended; currently granted with Statistics |
| Cookies vor der Einwilligung blockieren (block cookies before consent) | On, with cookie names `_ga` and `_ga_Q3WSLC1HVB` | Optional second layer, not tested |

**Google Analytics service**

- Service group: Statistics.
- Code-Ausführung deaktivieren: **On**. The service then only reports consent, and GTM does the tracking. If it stays off, the Borlabs service may run its own GA code and count visits twice.
- Priorisieren: Off. The service has no code of its own to run earlier.
- Make sure it carries no second measurement ID that duplicates `G-Q3WSLC1HVB`.

**Other settings**

- **Reset stored consents.** Visitors who consented before the change still have GTM recorded as Essential in their `borlabs-cookie`, so GTM keeps loading for them until Borlabs asks again. Look for a setting that resets all stored consents or raises the consent version. Status: not done.
- **GTM4WP plugin.** Switch off its container code output and keep its data layer, so no second GTM snippet or no-JavaScript fallback frame can contact Google. Status: not confirmed.
- **Banner.** “Accept” and “Reject” must be equally easy, nothing pre-ticked, and the cookie settings reachable on every page. The Hanover Administrative Court judgment of 19 March 2025 (10 A 5385/22) requires a reject option.

## Google Tag Manager changes

These changes are for container GTM-TD8R4DL2 (version 14 was the published version when read on 11 December). None is confirmed as made yet. Publish a new container version after the changes.

| Change | Where | Why |
| --- | --- | --- |
| Add the condition `Google Analytics Consent` equals `true` to the six Zenchef triggers | Each `zcf-bookings-*` trigger | The variable (Borlabs consent variable, key `google-analytics`) is true as long as Statistics is accepted |
| Do not use the Borlabs opt-in event as the trigger for those tags | Triggers | The event fires once per page load, at the moment of consent, not at each later click |
| Set “Require additional consent” to `analytics_storage` | Custom HTML tag “Listener Tag - Zenchef” only | Custom HTML tags have no built-in consent checks |
| Check Built-in Consent Checks (shows `analytics_storage`) | The six GA4 event tags | GA4 event tags already check it, no extra setting needed |
| Remove `optin_mail`, `optin_sms`, `partner_id` | Event parameters of `zcf_booking_confirmed` | Send only what you report on |
| Delete the rule that creates `zcf_booking_confirmed` from every `page_view` whose URL contains `https://authentikka.de` | Google tag event-creation rules, and GA4 Admin → Events → Create event | It counts ordinary page views as bookings |
| Choose one of two event name sets | Zenchef sends `zcf-bookings-*` events to GA4 itself, and the container sends `zcf_*` copies | Duplicate events skew reports |

Keep user-provided data collection off and auto redaction on. Both were already set that way in the published container.

## GA4 admin settings

These are in the GA4 property for `G-Q3WSLC1HVB`. They were not visible during testing, so none is confirmed.

1. Accept the data processing terms for the account.
2. Turn off Google signals and ads personalization, and the data sharing options you don’t use. Don’t link Google Ads unless you need it.
3. Turn off granular location and device data collection for the EU countries (Admin → Data collection and modification → Data retention, then the regions setting).
4. Set event data retention to 2 months. If you need 14 months for year-on-year user reports, keep 14 and keep the privacy policy’s “14 Monate” wording.
5. Keep user-provided data collection off and email redaction on.

GA4 does not log or store IP addresses, so no IP masking setting is needed.

## Zenchef tags and booking widget

The container’s Zenchef tags only measure. The widget itself is a separate consent question.

| Tag | Fires on | Parameters sent |
| --- | --- | --- |
| `zcf_booking_confirmed` | `zcf-bookings-booking_created` | restaurant\_id, branch, booking\_type, date, time, pax, room, partner\_id, optin\_sms, optin\_mail |
| `zcf_open_calendar` | `zcf-bookings-open_calendar` | restaurant\_id, branch |
| `zcf_choose_pax` | `zcf-bookings-choose_pax` | restaurant\_id, branch, pax |
| `zcf_choose_slot` | `zcf-bookings-choose_slot` | restaurant\_id, branch, time |
| `zcf_choose_room` | `zcf-bookings-choose_room` | restaurant\_id, branch, room |
| `zcf_choose_date` | `zcf-bookings-choose_date` | none |
| Listener Tag - Zenchef (custom HTML) | Borlabs Analytics opt-in event | writes the restaurant ID to `sessionStorage` |

**Open issue: the widget loads before consent.** The Zenchef SDK (`sdk.zenchef.com`) is in the theme header. In your recordings the widget contacted `bookings-middleware.zenchef.com` and AWS WAF servers before the first Google request. In the reject recording, AWS WAF requests still went out after the visitor rejected.

**Fix:** use a Borlabs content blocker or script blocker for `sdk.zenchef.com`, or a click-to-load button, so none of this runs before the visitor agrees. The SDK is written into the theme header, so this may need a theme edit. Whether a booking widget the visitor opens on purpose needs consent is a question for your data protection lawyer. Until it is fixed, the privacy policy must not say the widget loads only after release.

With GTM held back, Zenchef events that happen before consent sit in the data layer and are sent right after consent. They carry only a restaurant ID, so the risk is low.

## Test procedure and results

**How to test**

1. Use a private window, or delete the cookies `borlabs-cookie` and `borlabs-cookie-gcs` for authentikka.de (DevTools → Application → Cookies), then reload.
2. Open DevTools → Network, tick **Preserve log** and **Disable cache**, and filter for `GTM` before loading the page.
3. Do not click anything first. The list should stay empty.
4. Test reject, Statistics only and accept all, one at a time, and save a HAR file for each.
5. In Tag Assistant, accept Statistics first. It must reload the site to connect, so it shows your stored consent, not the first-visit default.

To see the true first-visit default, run this in the console before clicking anything. All seven types should be denied:

```javascript
JSON.stringify(dataLayer.filter(x=>x[0]==='consent').map(x=>Array.from(x)))
```

| Test | Expected | Result |
| --- | --- | --- |
| Fresh visit, no choice (built-in browser, 18 Dec) | No GTM or Google requests | Confirmed |
| Fresh visit, Network filter `GTM` (your Chrome) | Empty until Statistics is accepted | Confirmed by you |
| Statistics accepted | `gtm.js` from `googletagmanager.com` once, then `collect` requests started by it | Confirmed by you |
| Statistics only, HAR | `gcs=G101`, `npa=1`, analytics signal granted only | Confirmed |
| Accept all, HAR | `gcs=G111` | Confirmed |
| Reject, HAR | No Google requests | Partly confirmed: recording began after page load, calendar not opened |
| Tag Assistant after Statistics only | Ad types denied, analytics granted | Confirmed |
| Console check of first-visit default | All seven types denied | Not yet run |
| Double tracking (five `collect` requests after accepting) | Different events, no duplicates | Not yet checked |
| Existing visitors after consent reset | Banner appears, no GTM before choice | Not yet run |
| Reject from a clean start, then open the booking calendar | Nothing to Google | Not yet run |

## Open items, privacy policy and legal review

**To do**

- [ ] Reset stored Borlabs consents so existing visitors are asked again
- [ ] Move Personalization Storage to Marketing; Functionality and Security to Essential (optional)
- [ ] Add the consent condition to the six Zenchef triggers; set analytics\_storage on the listener tag
- [ ] Remove the `page_view` rule that creates `zcf_booking_confirmed`; choose one event name set
- [ ] Remove `optin_mail`, `optin_sms` and `partner_id` from the booking event
- [ ] Check the GA4 admin settings and the retention period
- [ ] Put the Zenchef widget behind a Borlabs content blocker or click-to-load button
- [ ] Switch off GTM4WP’s container code output, keep its data layer
- [ ] Check the two `collect` payloads for duplicate events
- [ ] Repeat the reject test from a clean start and open the booking calendar
- [ ] Confirm the consent banner shows in a normal browser (it did not render in the automated test browser)

**Privacy policy**

- Fill the placeholders in the marked-up draft (hosting provider, reservation data deletion period).
- Borlabs cookie duration: the settings say 182 days, the text says 6 months. Make them match.
- Check the Google Analytics role (processor or joint controller) and whether GA4 is linked to Google Ads.
- Check that the “Google Analytics deaktivieren” opt-out link works, or remove it.
- Do not publish the Zenchef wording (“loads only after release”) until the widget is blocked before consent.
- State the retention period you actually set in GA4.

**Legal**

- The US transfer relies on the EU-US Data Privacy Framework, which Google is certified under. It is under legal and political pressure, so plan for it to change. A self-hosted tool such as Matomo avoids the dependency.
- Have a data protection lawyer or officer review the final setup. Whether the AWS WAF requests need consent is for them to decide.

## Sources

Opened in full:

- [Borlabs: Setup Google Tag Manager (local) in Borlabs Cookie 3.0](https://borlabs.io/kb/setup-google-tag-manager-local-in-borlabs-cookie-3-0/)
- [Google: Consent Mode, basic and advanced](https://developers.google.com/tag-platform/security/concepts/consent-mode)

Seen in search results only, not opened in full:

- [TCI Law: Hanover Administrative Court, 19 March 2025, 10 A 5385/22, GTM and the reject button](https://www.tcilaw.de/en/german-court-google-tag-manager-only-permissible-with-consent/)
- [Google: granular location and device data in GA4](https://support.google.com/analytics/answer/12002752)
- [Google: EU-focused data and privacy in GA4](https://support.google.com/analytics/answer/12017362)
- [Secure Privacy: GA4 and the EU-US Data Privacy Framework](https://secureprivacy.ai/blog/google-analytics-4-gdpr-compliance)
- [Section 25 TDDDG and GA4](https://www.renezwarg.com/en/services/google-analytics-privacy/ga-tdddg-section-25-consent-analytics.html)

Own files and tests: the GTM container read on 11 December 2026, your Borlabs settings screenshot, Tag Assistant screenshots, and the HAR files recorded on 18 December 2026.
