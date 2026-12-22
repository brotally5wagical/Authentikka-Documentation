# Store category bar with `[store_menu]` (desktop bar + dropdown on tablet and phone)

What you get:

- **Desktop (above 1024px):** a bar of equal-width boxes with thin dividers, styled like the Hauptmenu, sitting directly on top of the category tiles.
- **Tablet and phone (1024px and below):** one full-width "All Products" button. Tapping it slides open a list of all categories, one under another. Tapping again closes it.

The bar is built from a normal WordPress menu, so you manage the categories under **Appearance → Menus**.

---

## Step 1 – Create the menu

1. In WordPress go to **Appearance → Menus** and click **Create a new menu**.
2. Name it exactly `Store Kategorien` and click **Create Menu**.
3. Do **not** tick any "Display location" (Hauptmenu and Footermenu must stay as they are).
4. Under **Custom Links** add:
   - URL: `https://authentikka.de/store`
   - Link text: `Alle Produkte`
   - Click **Add to Menu**. Keep it as the **first** item.
5. Open the **Product categories** box (via "Screen Options" at the top right if hidden), tick the categories you want, and click **Add to Menu**.
6. Drag the items into your preferred order and click **Save Menu**.

> The first item ("Alle Produkte") is hidden in the dropdown on tablet and phone, because the button already says "All Products". Keep it first in the menu anyway, because it is shown in the desktop bar.

---

## Step 2 – Add the shortcode (with the dropdown button)

1. Install and activate the free plugin **Code Snippets**.
2. Go to **Snippets → Add New** (or open your existing `Store menu shortcode` snippet and replace its code).
3. Paste:

```php
add_shortcode( 'store_menu', function () {
    $menu = wp_nav_menu( array(
        'menu'        => 'Store Kategorien',
        'container'   => 'nav',
        'menu_class'  => 'store-nav',
        'menu_id'     => 'store-nav-list',
        'echo'        => false,
        'fallback_cb' => false,
    ) );

    return '<div class="store-nav-wrap">'
         . '<button type="button" class="store-nav-toggle" aria-expanded="false" aria-controls="store-nav-list">'
         . 'All Products<span class="store-nav-icon" aria-hidden="true"></span>'
         . '</button>'
         . $menu
         . '</div>';
} );

add_action( 'wp_footer', function () { ?>
<script>
document.addEventListener('click', function (e) {
  var btn = e.target.closest('.store-nav-toggle');
  if (!btn) return;
  var wrap = btn.closest('.store-nav-wrap');
  var open = wrap.classList.toggle('is-open');
  btn.setAttribute('aria-expanded', open ? 'true' : 'false');
});
</script>
<?php } );
```

4. Leave it set to run **everywhere** and click **Save Changes and Activate**.

The label on the button is the text `All Products` in the middle of the snippet. Change it there if you want a different label.

---

## Step 3 – Place the shortcode on the Store page

1. Open the Store page in the editor.
2. Add (or reuse) an **HTML** module directly **above** the category tiles.
3. Enter only: `[store_menu]`
4. Save and publish.

If you see the raw text `[store_menu]` on the live page instead of the menu, your module doesn't run shortcodes. Use a Text or Shortcode module if your editor has one.

---

## Step 4 – Add the CSS

Go to **Appearance → Customize → Additional CSS**. Delete any earlier store-nav CSS and paste everything below.

```css
/* ==========================================================
   Store category bar – matches the Hauptmenu
   ========================================================== */

/* ---------- Bar (all screen sizes) ---------- */
.store-nav {
  display: flex;
  flex-wrap: nowrap;
  list-style: none;
  margin: 0;                 /* no gap above or below the bar */
  padding: 0;                /* no inset */
  border: 0;
  border-top: 1px solid var(--theme-foreground-color);   /* only the top line */
}

/* works for <ul><li><a>…</a></li></ul> and <nav><a>…</a></nav> */
.store-nav > li,
.store-nav > a {
  flex: 1 1 0;               /* equal width for every item */
  min-width: 0;              /* long names can shrink fairly */
  margin: 0;
  padding: 0;
  border-right: 1px solid var(--theme-foreground-color);
}
.store-nav > li:last-child,
.store-nav > a:last-child {
  border-right: 0;
}

.store-nav a {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 45px;
  padding: 0 8px;
  box-sizing: border-box;
  font-family: Karla, sans-serif;
  font-size: 15px;
  font-style: normal;
  font-weight: 400;
  line-height: 16px;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  text-align: center;
  text-decoration: none;
  color: var(--theme-foreground-color);
  transition: background-color 0.3s;
}

/* hover + current category (same beige as the active Store button) */
.store-nav a:hover,
.store-nav a.is-active,
.store-nav .current-menu-item > a,
.store-nav .current-menu-parent > a {
  background-color: #e8d5b5;
}

/* the toggle button only exists on tablet and phone */
.store-nav-toggle { display: none; }


/* ==========================================================
   Tablet and phone (1024px and below): dropdown
   ========================================================== */
@media (max-width: 1024px) {

  .store-nav-wrap { border-top: 1px solid var(--theme-foreground-color); }

  /* "All Products" button */
  .store-nav-toggle {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    width: 100%;
    height: 45px;
    margin: 0;
    padding: 0 16px;
    background: transparent;
    border: 0;
    border-radius: 0;
    cursor: pointer;
    font-family: Karla, sans-serif;
    font-size: 15px;
    font-weight: 400;
    line-height: 16px;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    color: var(--theme-foreground-color);
    transition: background-color 0.3s;
  }
  .store-nav-toggle:hover,
  .store-nav-wrap.is-open .store-nav-toggle { background-color: #e8d5b5; }

  /* chevron that flips when open */
  .store-nav-icon {
    width: 7px;
    height: 7px;
    border-right: 1.5px solid currentColor;
    border-bottom: 1.5px solid currentColor;
    transform: rotate(45deg) translateY(-2px);
    transition: transform 0.3s;
  }
  .store-nav-wrap.is-open .store-nav-icon { transform: rotate(-135deg) translateY(-2px); }

  /* dropdown list: collapsed until opened, with a smooth slide */
  .store-nav-wrap .store-nav.store-nav {
    display: flex;
    flex-direction: column;
    flex-wrap: nowrap;
    margin: 0 !important;
    padding: 0 !important;
    border-top: 0;
    max-height: 0;
    overflow: hidden;
    opacity: 0;
    visibility: hidden;      /* keeps closed links out of keyboard/screen-reader reach */
    transition: max-height 0.4s ease, opacity 0.3s ease, visibility 0s linear 0.4s;
  }
  .store-nav-wrap.is-open .store-nav.store-nav {
    max-height: 600px;       /* more than the list will ever need */
    opacity: 1;
    visibility: visible;
    border-top: 1px solid var(--theme-foreground-color);
    transition: max-height 0.4s ease, opacity 0.3s ease, visibility 0s;
  }

  /* list items: one per row */
  .store-nav-wrap .store-nav.store-nav > li {
    flex: none;
    width: 100%;
    border-right: 0;
    border-bottom: 1px solid var(--theme-foreground-color);
  }
  .store-nav-wrap .store-nav.store-nav > li:last-child { border-bottom: 0; }

  /* "All Products" is now the button, so hide its first list entry */
  .store-nav-wrap .store-nav.store-nav > li:first-child { display: none; }

  .store-nav-wrap .store-nav a { height: 45px; padding: 0 16px; }
}

/* visitors who prefer reduced motion: no animation */
@media (max-width: 1024px) and (prefers-reduced-motion: reduce) {
  .store-nav-wrap .store-nav.store-nav,
  .store-nav-icon { transition: none; }
}
```

---

## Step 5 – Check it

1. Clear any caching plugin's cache and reload the Store page.
2. **Desktop:** you see one row of equal boxes with dividers, sitting right on the tiles.
3. **Phone or tablet** (or make your browser window narrow): you see only "All Products ⌄". Tap it and the list slides open. Tap again and it closes.

---

## Quick adjustments

| What you want | Change |
|---|---|
| Different button label | Change `All Products` in the snippet |
| Beige highlight matching your Store button exactly | Replace `#e8d5b5` (inspect the Store button, copy its `background-color`) |
| Dropdown opens faster or slower | Change the `0.4s` values (max-height and the `visibility` delay together) |
| More categories than fit in the dropdown | Increase `max-height: 600px` |
| Dropdown instead of bar on small laptops (long names get tight) | Change `1024` to `1280` in the `@media` rules |
| Keep a link to the overview in the dropdown | Delete the `li:first-child { display: none; }` rule and rename the button, for example "Categories" |
| Inset look (10px space around the bar) | Set `padding: 10px` on `.store-nav` (the dividers then no longer reach the page lines) |

## If something looks wrong

- **Raw `[store_menu]` text on the page:** the module doesn't run shortcodes; use a Text or Shortcode module.
- **Menu doesn't show:** the menu name must be exactly `Store Kategorien`, and the snippet must be active.
- **Uneven item widths on desktop:** look for a stray `}` in the CSS, since one extra closing brace makes the browser ignore the next rule.
- **Old design still showing:** clear the cache and remove any older store-nav CSS blocks.
