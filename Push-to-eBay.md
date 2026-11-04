# Push to eBay

Push creates eBay listings from WooCommerce products, and updates them. Build products in WordPress (titles, descriptions, images, variations) and push them to eBay one at a time or in bulk.

The whole flow lives in the **eBay Listing** tab of each product's Product Data panel.

---

## Before You Start

1. **eBay Business Policies** must be enabled on your seller account. Most accounts have them. If not, enroll at [bizpolicy.ebay.com](https://bizpolicy.ebay.com).
2. **Connect to eBay** in **TCGiant Sync -> Settings**, if you haven't already.

### Your push defaults

In **TCGiant Sync -> Settings -> Push to eBay Settings**:

1. Press **Fetch / Refresh Policies from eBay**. This loads your shipping, return and payment policies.
2. Choose your default **Business Policies**.
3. Set a **Default eBay Category**, **Item Location** and **Postal Code**.
4. Optionally set a default **Condition Type**, **Default Listing Type & Duration**, an **eBay Price** rule, **Best Offer** and **GPSR** fields.
5. Click **Save Export Settings**.

Every setting is described in [Settings and Data Mapping](Settings-and-Data-Mapping#push-to-ebay-settings).

> **Tip:** Press **Fetch / Refresh Policies from eBay** again whenever you change a policy on eBay. The [template](Templates) policy blocks and the check for policies eBay keeps for motor vehicles only both use what it fetched.

---

## The eBay Listing Tab

The tab is in steps:

```
1. Item Type         Trading Cards | Coins | All Other
2. eBay Category     Suggest Category from Title | Browse eBay Categories | list | custom ID
3. Condition         Graded (grader, grade, cert) | Ungraded | a plain condition for All Other
4. Listing Options   Listing Type, Listing Duration, Shipping Policy, Send my shop defaults
5. Item Specifics    what eBay requires in the category, and what would be sent
6. Push to eBay      readiness checklist, Push / Update, Verify, Link, End Listing
```

It also has an **eBay Price** section ([eBay Price](eBay-Price)), a **Listing template and eBay description** section ([Templates](Templates)), and the **Import Sync Log**.

### 1. Item Type

- **Trading Cards** - Pokemon, MTG, Yu-Gi-Oh, Sports
- **Coins** - US, World, Bullion, Paper Money
- **All Other** - anything else: electronics, clothing, parts. Plain eBay conditions, no grading.

### 2. eBay Category

eBay takes only a bottom-level (leaf) category.

- **Suggest Category from Title** asks eBay for the categories that match your product's title, exactly as it is written.
- **Browse eBay Categories** walks eBay's category tree.
- Or pick from the list, or type a category number.

For single trading cards, eBay files cards with grading and condition details in three categories: **CCG Individual Cards** (Pokemon, Magic, Yu-Gi-Oh!, Lorcana, One Piece and every other card game; the game goes in the "Game" item specific), **Non-Sport Trading Card Singles** and **Sports Trading Card Singles**.

**eBay Motors Parts & Accessories:** if your **Primary eBay Marketplace** is eBay United States, you can push into eBay Motors Parts & Accessories categories. "eBay Motors: Parts & Accessories" is at the end of the top list in **Browse eBay Categories**, and **Suggest Category from Title** names them "eBay Motors > ...". Set the Item Type to **All Other** for them. Not supported: new listings of whole vehicles, and parts compatibility (which vehicles a part fits; add it on eBay, where an Update leaves it alone).

### 3. Condition

- **Graded**: the grader, the grade, and optionally the certification number (up to 30 characters).
- **Ungraded**: the card or coin condition.
- **All Other**: a plain eBay condition such as New, Used or For parts or not working.

### 4. Listing Options

- **Listing Type**: Fixed Price or Auction. Fixed Price listings always run until cancelled (Good 'Til Cancelled); auctions run for a set number of days.
- **Listing Duration**.
- **Shipping Policy**: override your default shipping policy for this product.
- **Send my shop defaults (category, condition, business policies, location, handling time) to eBay with this listing**: see [Updating a listing imported from eBay](#updating-a-listing-imported-from-ebay).

### 5. Item Specifics

When you open it, the plugin asks eBay which item specifics your category requires and shows each one with the value that would be sent, where it came from, and whether it is missing. Fill in the gaps there, choosing from eBay's own values where it publishes a list. Values entered here are kept with the listing settings, not added to your WooCommerce attributes.

### 6. Push to eBay

The readiness checklist checks the category, condition, business policies, images, title length and item specifics before you push. When it says **Ready to push**, press **Push to eBay**.

- **Verify** tests the listing with eBay without creating it, and shows the estimated fees in your marketplace's currency.
- A product already linked to a listing shows **Update** instead, and an Update revises that listing.
- A product whose listing has ended shows **Relist on eBay**.
- **Link to this listing**: already listed this item on eBay yourself? Type its item number to link the product to it, so pushing updates that listing instead of creating a second one. **Unlink** forgets the connection; your eBay listing is not changed.
- **End Listing** ends the listing on eBay. Auto-Relist leaves a listing you end this way alone.

---

## Updating a Listing Imported from eBay

An Update of a listing that was first created on eBay sends only what the product changes: its title, description, price, quantity, SKU and item specifics, and a category, condition or shipping policy only if you chose one for that product on its eBay tab. The listing's own category, condition and grading, business policies, location and handling time stay as they are on eBay. Its photos are left as they are while the product has exactly the listing's photos, in the same order.

Listings you pushed from WooCommerce are sent your shop defaults, as before.

To change this for one product, tick or untick **Send my shop defaults ... to eBay with this listing** under **Listing Options**. To change it for many, use the bulk actions on the [Listings screen](Listings-and-Stock-Review#bulk-actions) or WooCommerce's Products list.

---

## Pushing in Bulk

1. Go to **Products -> All Products**, or **TCGiant Sync -> Listings**.
2. Tick the products.
3. Choose **Push to eBay** from **Bulk Actions** and apply.

Pushes are queued and run in the background, so you can leave the page.

Bulk pushes from one site are limited to **2,000 products a day** by default, so a whole catalogue pushed again cannot use up the eBay calls every TCGiant shop shares. Products past the limit are not queued, and the notice says how many. Change the limit (50 to 20,000) in **Listing Templates -> Template settings -> Limits**. Pushing a product from its own screen does not count.

---

## Checked Before Anything Reaches eBay

These are refused on your site, with a message saying why and what to do, instead of being sent for eBay to refuse:

| Refused | What to do |
|---|---|
| A new listing for a trading card outside CCG Individual Cards, Non-Sport Trading Card Singles and Sports Trading Card Singles (eBay US, UK, Australia and Canada) | Choose one of the three with **Browse eBay Categories**, or set the Item Type to **All Other** |
| A new listing in a coin parent category (Coins: US, World, Canada, Ancient and Medieval) on eBay US | Choose a subcategory with **Browse eBay Categories** |
| A shipping or payment business policy eBay keeps for motor vehicles only (eBay US) | Choose another policy, or press **Fetch / Refresh Policies from eBay** if you have changed it on eBay |
| A new listing of a whole vehicle; a Trading Cards or Coins Item Type in an eBay Motors category | Not supported; use **All Other** for parts |
| A price under 0.99, from the eBay price rule, tax or a product's own eBay price | Raise the price |
| A templated description over eBay's 500,000-character limit | Shorten the template or description |
| A required item specific that is empty | Fill it in under **Item Specifics** |

For the card and coin categories, an Update of a listing already live on eBay still goes, with a warning on the tab. The business policy check covers new listings, Verify, and Updates that send your business policies.

---

## Variable Products

Variable products push as multi-variation eBay listings. Each variation's price, stock and SKU are sent, and stock is sent to each variation by its SKU. eBay does not allow Best Offer on listings with variations, so it is never sent for them.

---

## Best Offer and GPSR

Set them in **Settings -> Push to eBay Settings**:

- **Best Offer**: **Enable Best Offer on new listings**, with **Auto-Accept at** and **Auto-Decline below** thresholds. It goes on new fixed-price listings of products that use your defaults, never on listings imported from eBay, and never on listings with variations.
- **GPSR Compliance, EU Product Safety**: the manufacturer's name and address, and the EU Responsible Person. They go on new listings and on Updates of listings you pushed, in eBay's product safety fields.

---

## Stock After a Push

While **Send website stock changes to eBay?** is Yes, a website sale, refund, cancellation or stock edit updates the linked eBay listing. The listing is read first, so eBay is never sent more than it already shows. At 0, the listing is ended if **Auto-end listing when stock reaches 0?** is Yes; with No, 0 is sent and the listing stays live but hidden from search, through eBay's Out-of-Stock control.

To relist ended listings that still have stock automatically, see [Auto-Relist](Listings-and-Stock-Review#auto-relist).

---

## What Gets Pushed

| WooCommerce | eBay |
|---|---|
| Product name | Title (up to 80 characters) |
| Description, or the eBay-only description, in a template if one applies | Description |
| Regular price, the product's eBay price, or the eBay price rule | Price |
| Stock quantity | Quantity |
| Product images (up to 24) | Photos |
| SKU | Custom label |
| Attributes and the Item Specifics section | Item specifics |
| Variations | Multi-variation listing |
| Item Type and Condition | Condition and condition descriptors |
| Category | Primary category |
| Business Policies | Shipping, return and payment policies |
| Weight and dimensions (if **Send Package Weight and Size to eBay?** is on) | Package details |

---

## Next Steps

- **[Templates](Templates)** - Design what your eBay descriptions look like
- **[eBay Price](eBay-Price)** - Sell at a different price on eBay
- **[Listings and Stock Review](Listings-and-Stock-Review)** - Manage what is on eBay
- **[Troubleshooting and Logs](Troubleshooting-and-Logs)** - Diagnose push errors
