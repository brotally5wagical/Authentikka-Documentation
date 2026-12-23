# Authentikka Store: setting up categories, products, category pages and the store tiles

This is the order to work in. Each step depends on the one before it:

1. Create the product categories
2. Create the individual products in WooCommerce
3. Create a category page for each category (showing its products)
4. Update the Store page with a tile for each category
5. Check everything, then go live

Do the work on the staging site first (`authentikka.de/defiant/`), check it, then repeat it or copy it to the live site.

---

## Before you start

**Naming rules** (they save work later):

- Use short, clean category names. The name is what visitors see on tiles and in the category bar.
- The **slug** (the URL part) decides the page address. Use lowercase, no spaces, no umlauts: `dips-sauces`, not `Dips & Sauces`.
- Keep one slug per category and reuse it everywhere (category, category page, menu link, tile link).

**Address structure used on the store:**

| What | Address |
|---|---|
| Store page (all products) | `authentikka.de/store` |
| A category page | `authentikka.de/store/<category-slug>` (for example `/store/masalas`) |
| A single product | `authentikka.de/store/produkt/<product-slug>` |

**Current categories** (the slugs below are suggestions; check each one against what is actually in your shop):

| Category | Suggested slug | What goes in it |
|---|---|---|
| Masalas | `masalas` | Spice blends (Chai Masala, Tandoori Masala, …) |
| Chai | `chai` | Tea blends (Assam, Darjeeling, Masala, Cardamom) |
| Currys | `currys` | Makhani, Korma |
| Dips & Sauces | `dips-sauces` | Mango Chutney, Mix Veg Achaar |
| Bundles | `bundles` | All bundles |
| Merchandise | `merchandise` | T-shirts, bags, diya, candle |
| Curated | `curated` | Incense, notebooks |
| Indische Süßigkeiten | `indische-suessigkeiten` | Mithai |
| Awara | `awara` | The AWARA collection |
| Gutschein | `gutschein` | Vouchers |
| Tickets | `tickets` | Event and workshop tickets |
| Weine | `weine` | Wines |

A product can sit in more than one category (for example a bundle in both "Bundles" and "Masalas").

---

## Step 1: Create the product categories

1. In WordPress admin go to **Products → Categories**.
2. In the left form fill in:
   - **Name:** for example `Masalas`
   - **Slug:** for example `masalas`
   - **Parent category:** `None` (unless it is a sub-category)
   - **Description:** optional; a short sentence is fine
   - **Thumbnail:** upload the picture you want on the category tile (a square or 4:3 image, at least 800 px wide, so all tiles match)
3. Click **Add new category**.
4. Repeat for every category in the table above.
5. To control the order in which categories appear, drag them in the category list (WooCommerce keeps that order), or use the **Order** field if your site has one.

**Check:** the list under **Products → Categories** shows every category with its thumbnail and a count of 0 products.

---

## Step 2: Create the individual products

### 2.1 A simple product (one price, no options)

1. Go to **Products → Add New**.
2. **Product name:** the visible title, for example `Tandoori Masala`. Put the pack size in the short description (for example "50 g").
3. In the box **Product data**, keep **Simple product** selected, then fill in:
   - **General → Regular price:** the gross price in EUR, for example `6.90`
   - **General → Tax status:** `Taxable`
   - **General → Tax class:** choose the VAT rate:
     - `Reduzierte Rate` (7%) for food
     - `Standard` (19%) for non-food such as candles, bags and shirts
   - **Inventory:** set **Stock status** to `In stock`. If you track quantity, tick **Manage stock** and enter the quantity.
   - **Shipping:** enter the weight (in kg) and dimensions so shipping can be calculated.
4. **Product short description** (the box below the editor): one or two plain sentences. This text is shown next to the product and is also used as the description in the Meta catalog, so write it in full sentences.
5. **Product description** (the main editor): the longer story, ingredients, allergens and so on.
6. Right-hand side:
   - **Product categories:** tick the right category (or several).
   - **Product image:** the main photo, square, at least 1000 × 1000 px.
   - **Product gallery:** more photos.
7. Click **Publish**.

### 2.2 A variable product (options such as size or colour)

Use this for T-shirts (size), diya (colour), incense (scent) and Mithai (type and weight).

1. **Products → Add New**, enter the name, and set **Product data** to **Variable product**.
2. Open the **Attributes** tab:
   - Click **Add new** (or choose an existing attribute such as `Größe`).
   - Enter the values separated by `|`, for example `S | M | L`.
   - Tick **Used for variations** and **Visible on the product page**, then click **Save attributes**.
3. Open the **Variations** tab:
   - Choose **Create variations from all attributes** and click **Go**.
   - Open each variation and set its **Regular price**, **Stock status** and (if you have one) its own image. Set the **Tax class** to `Same as parent` unless that variation has a different rate.
   - Click **Save changes**.
4. Add categories, images and descriptions as in 2.1, then click **Publish**.

### 2.3 Bundles

A bundle is one product sold at one price that contains several items. If a bundle mixes food (7%) and non-food (19%), each item must keep its own tax rate. See the separate VAT documentation (the spreadsheet "Authentikka bundles – VAT calculation") for the bundle plugin settings and for how the tax is split. Rule of thumb:

- Bundle of **food only** → tax class `Reduzierte Rate`
- Bundle of **non-food only** → tax class `Standard`
- **Mixed** bundle → set it up with a bundle plugin that splits the price per item, so each line keeps its own rate

Put every bundle in the `Bundles` category, and also in the category of its main content if you want it to show on that category page.

### 2.4 Special cases

- **Tickets** are WooCommerce products connected to Tickera events. Create them from the event, then assign them to the `Tickets` category.
- **Vouchers** go in `Gutschein`.
- **Wines** go in `Weine`.
- Items that can only be picked up in the restaurant (for example Mithai) should say so in the short description.

### 2.5 Product checklist

Before you publish each product, check:

- [ ] Name and short description filled in
- [ ] Correct category ticked
- [ ] Price and **tax class** set
- [ ] Main image added
- [ ] Stock status set
- [ ] Weight entered (needed for shipping)

---

## Step 3: Create a category page for each category

Each category gets its own WordPress page that shows only that category's products. The page address becomes `/store/<category-slug>`.

### 3.1 Create the page

1. Go to **Pages → Add New**.
2. **Title:** the category name, for example `Masalas`.
3. In **Page attributes** (or **Page Settings**), set **Parent** to your `Store` page, so the address becomes `/store/masalas`. Make sure the **slug** equals the category slug.
4. Set the page **Template** to the same one your Store page uses, so the header and footer match.

### 3.2 Add the product grid

Add the grid to the page content in your builder's text or HTML module, using the WooCommerce shortcode:

```
[products category="masalas" columns="3" limit="-1" orderby="menu_order" order="ASC"]
```

What it does:

| Part | Meaning |
|---|---|
| `category="masalas"` | Shows only products in the category with this slug. For several categories separate them with commas: `category="masalas,chai"` |
| `columns="3"` | Number of products per row on desktop |
| `limit="-1"` | Shows every product (no limit) |
| `orderby="menu_order"` | Uses the order you set in WooCommerce. Alternatives: `title`, `date`, `price` |

If your builder has a **Products** or **Product grid** module, you can use it instead: pick the category in the module settings.

Wording on the page:

- Put a **heading** above the grid (for example "Masalas").
- Add one or two sentences of introduction (these also help search engines).
- If a category is empty, don't publish its page yet, or the grid shows nothing.

### 3.3 Check

Open `authentikka.de/store/masalas` (on staging: `authentikka.de/defiant/store/masalas`) and check:

- [ ] Only the right products appear
- [ ] Each product opens its product page
- [ ] The page looks right on a phone

Repeat for each category.

---

## Step 4: Update the Store page with category tiles

The Store page shows a tile for every category: a picture with the category name, linking to the category page.

### 4.1 Build the tiles with your page builder

1. Open the Store page in the editor.
2. Choose the **33% block** layout, which creates three equal columns in one row (three tiles per row, as in the mockups). For a second row of tiles, add another 33% block.
3. In each column add an **image** module and set:
   - **Image:** the category picture (use the same size for all tiles)
   - **Link:** the category page, for example `/store/masalas`
   - **Title or caption:** the category name
4. Repeat for every category and put them in the order you want.
5. Save the page.

### 4.2 Or build the tiles with one HTML module

If you prefer to manage all tiles in one place, use an **HTML** module and paste this. Replace the image paths and links with your own.

```html
<div class="store-tiles">
  <a class="store-tile" href="/store/masalas">
    <img src="/wp-content/uploads/2026/12/masalas.jpg" alt="Masalas" loading="lazy">
    <span class="store-tile__title">Masalas</span>
  </a>
  <a class="store-tile" href="/store/chai">
    <img src="/wp-content/uploads/2026/12/chai.jpg" alt="Chai" loading="lazy">
    <span class="store-tile__title">Chai</span>
  </a>
  <a class="store-tile" href="/store/currys">
    <img src="/wp-content/uploads/2026/12/currys.jpg" alt="Currys" loading="lazy">
    <span class="store-tile__title">Currys</span>
  </a>
  <!-- copy one block per category -->
</div>
```

Add this to **Appearance → Customize → Additional CSS**:

```css
.store-tiles {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 4px;
}
.store-tile {
  position: relative;
  display: block;
  aspect-ratio: 4 / 3;
  overflow: hidden;
  text-decoration: none;
}
.store-tile img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.4s ease;
}
.store-tile:hover img { transform: scale(1.04); }
.store-tile__title {
  position: absolute;
  left: 0; right: 0; bottom: 0;
  padding: 14px 16px;
  font-family: Karla, sans-serif;
  font-size: 15px;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  text-align: center;
  color: #fff;
  background: linear-gradient(to top, rgba(0,0,0,.55), rgba(0,0,0,0));
}
@media (max-width: 1024px) { .store-tiles { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 600px)  { .store-tiles { grid-template-columns: 1fr; } }
```

Three columns on desktop, two on tablet, one on phone.

### 4.3 Add the category bar above the tiles

Put the `[store_menu]` shortcode in an HTML module just above the tiles. See the separate guide **store-navbar.md** for the full setup (menu, snippet, CSS, phone dropdown).

### 4.4 Add a short heading and "All products" if needed

If you want a way to see everything at once, add a final tile or button "Alle Produkte" using the same shortcode as in step 3 without a category:

```
[products columns="3" limit="-1" orderby="menu_order"]
```

---

## Step 5: Check, then go live

**On staging, check:**

- [ ] Every tile links to the right category page (click each one)
- [ ] Every category page shows only its own products
- [ ] Prices and tax: add a product to the cart and check the VAT line at checkout (7% for food, 19% for non-food)
- [ ] The category bar and the phone dropdown work
- [ ] Everything looks right on a phone and on a tablet
- [ ] No empty categories are shown

**Going live:**

1. Repeat the steps on the live site (or copy the pages and settings across).
2. Clear any caching plugin's cache.
3. Open `authentikka.de/store` in a private window and click through every tile.

---

## After the store is set up

- **New product:** do step 2, tick its category. It appears on the category page automatically (the shortcode lists everything in the category).
- **New category:** do steps 1, 3 and 4, and add it to the `Store Kategorien` menu (**Appearance → Menus**) so it shows in the category bar.
- **Meta catalog:** the filled Meta template is built from the product name, short description, price, link and first image. After adding products, regenerate the catalog file so it stays in sync. Wines, tickets and vouchers are not included.

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Category page shows a 404 | The page isn't published, or its slug doesn't match the link | Check the page is published and its address is `/store/<slug>` |
| Category page is empty | Wrong slug in the shortcode, or products aren't in the category | Check `category="…"` matches the category slug exactly, and that the products are published |
| Product missing from the page | Product is a draft, or **Catalog visibility** is set to hidden | Publish it and set visibility to "Shop and search results" |
| Wrong VAT on a product | Tax class not set | Open the product and set the tax class (7% or 19%) |
| Tiles are different sizes | The pictures have different proportions | Use the same ratio (for example 4:3) for every tile image |
| Product doesn't show on the Store page tile | Tiles link to category pages, not products | That's expected; products appear on the category page |
