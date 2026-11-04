# Listing Templates

A listing template designs what your eBay listing's description shows, around your product's own description: a header with your logo or banner, the condition and grading, your item specifics, your return and handling terms, and a link to your eBay Store.

Templates arrived in 3.27.8. **Nothing changes until you choose one.** The default template is **None**: every listing is sent the plain WooCommerce description, exactly as before, until you choose a default, a category rule or a template on a product.

Everything here is under **TCGiant Sync -> Listing Templates**, which has four views: **Templates**, **Blocks**, **Template settings** and **Switching from WP-Lister**.

---

## Starting a Template

Under **New template** on the **Templates** view:

- **Five starters**: **Clean**, **Trading cards**, **Coins**, **Sealed or general** and **Dark**. Press **Start from this** on one.
- **Blank**: just the description, for writing your own.
- **Import a template file**: a `.tcgiant-template.json` file exported from TCGiant Sync, uploaded or pasted.
- **Switching from WP-Lister**: convert a WP-Lister for eBay template. See [Coming from WP-Lister](#coming-from-wp-lister).

Each new template starts as a **Draft**, with nothing assigned. A draft can be previewed but is never used for listings: set its **Status** to **Published** and save it before you assign it.

The starters' fixed headings ("Item specifics", "Returns" and so on) are written in English unless the plugin is translated into your language.

---

## The Editor

### Design form

Every starter is built on the design form, so you can finish a template without touching code:

- **Accent colour**, **Text on the accent** and **Page background** (colours are #rrggbb; the text colour is worked out from the background, so a dark page gets light text).
- **Logo** and **Banner image**, from your Media Library.
- **Parts shown**: the header, short description, grading line, item specifics table, returns, handling time and image gallery.

### HTML and CSS

Optional. Edit the template's HTML and CSS directly, with placeholders:

| Syntax | Meaning |
|---|---|
| `{{x}}` | Puts a value in, escaped |
| `{{{x}}}` | Puts in markup the plugin has already cleaned (the description, the tables, the blocks) |
| `{{#x}}...{{/x}}` | Shows a part only when `x` has something in it |

The **Insert** panel lists every placeholder, among them:

- **Product**: `{{title}}`, `{{{description}}}`, `{{{short_description}}}`, `{{sku}}`, `{{condition_name}}`, the grading line `{{#grading}}{{grader}} {{grade}} {{cert}}{{/grading}}`, `{{{specifics_table}}}`, `{{{variations_table}}}`
- **Images**: `{{main_image}}`, `{{image.2}}` (1 to 24), `{{#images}}...{{/images}}`, `{{{gallery}}}` (up to 6 images)
- **Your policies and shop**: `{{{policy.returns}}}`, `{{{policy.handling}}}`, `{{shop_name}}`, `{{logo_url}}`, `{{ebay_store_url}}`
- **Design form**: `{{design.accent}}`, `{{design.background}}`, `{{design.logo_url}}` and the rest
- Your WooCommerce attributes as `{{attr.name}}`, product meta you allow as `{{meta.key}}`, and your text blocks as `{{{block.name}}}`

An unknown placeholder renders empty, and the preview says so. Keep the layout in inline styles: if eBay drops the stylesheet, the description still reads.

**Description formatting** decides how your product description is prepared: **WordPress only** (its paragraphs, blocks and shortcodes) or **Everything** (whatever your site adds to descriptions, other plugins included).

### Versions

**Save as a new version** keeps the one before it. The last ten are listed under **Versions**, each with **Restore this version** and a line-by-line comparison. Saving sends nothing to eBay: listings using the template get it on their next push.

---

## Blocks

The **Blocks** view has two kinds:

- **Policy blocks** - **Returns** and **Handling time**, written from the Business Policies a push sends, so the description never disagrees with the terms eBay shows. Returns says whether returns are accepted, the period and who pays return shipping. Handling time gives the handling time only, never shipping services or costs. For a listing imported from eBay, they show that listing's own policies. They are in English only in this version.
- **Text blocks** - text you use in several templates (about your shop, how you grade, how you pack). Put one in a template with `{{{block.name}}}`.

Press **Fetch / Refresh Policies from eBay** in **Settings** once after updating, and again whenever you change a policy on eBay, so the policy blocks have the details.

---

## Preview

**Preview** shows exactly the description a push would send for a product you choose, with your unsaved changes:

- **Width**: **Desktop**, **Tablet** or **Phone (375 px)**.
- **Warnings**: anything eBay may refuse or that reads badly.
- **Removed before sending**: what the cleaning took out, and why.
- **Check with eBay**: asks eBay to check the listing without creating it. One eBay call a press; 20 a day unless you change it in **Template settings** (0 to 200).

A template imported or converted from elsewhere can name pictures and stylesheets on other sites, and the preview loads them in your browser, so convert only templates you trust.

---

## eBay's Content Rules

Before a templated or eBay-only description is sent, the plugin removes what eBay refuses or shows badly:

- scripts, forms, frames and other active content;
- links that leave eBay (links stay only to eBay's own sites);
- pictures not served over https.

The editor and the preview also **warn** about, without removing:

- an email address, a phone number, or a social media handle or name - eBay bans contact details in a listing;
- a web address that is not eBay's - eBay allows links and addresses for its own pages only;
- a payment word - only name methods buyers can choose in eBay checkout;
- text that looks like script, which eBay's active-content check refuses;
- a fixed width over 700 px, which makes the listing scroll sideways on a phone.

A templated description over eBay's limit of 500,000 characters is stopped before it is sent, with a message saying so.

### On phones

Every starter keeps its layout in inline styles, has no fixed width over 700 px, and reads at 375 px. Pictures get `max-width:100%`, so they shrink to the screen. Use the preview's **Phone (375 px)** width to check your own templates.

---

## Choosing Which Template a Listing Uses

In **Template settings -> Which template a listing uses**, first match wins:

1. a template chosen on the product's eBay tab;
2. its WooCommerce category (**By WooCommerce category**: a rule covers the category and every category inside it; the most specific category wins, then the lower **Priority** number);
3. the **Default template**;
4. **None** (the plain WooCommerce description).

On a product's **eBay Listing** tab, **Listing template and eBay description** has:

- **Listing template**: **Follow the rules**, **None (plain description)**, or any published template, with a **Preview** link.
- **eBay-only description**: optional. When filled, eBay is sent this instead of the website description, in the template or on its own.

To set the template of many products at once, select them on WooCommerce's Products list and choose **eBay template: ...** from the bulk actions.

A template is used for new listings and for listings you push or revise again. Listings already on eBay keep their description until then. A product listed on an eBay site other than your Primary eBay Marketplace keeps the plain description.

---

## Template Settings

- **Your shop, for the templates**: **Shop name**, **Logo** (shown only when your site serves it over https), **Your eBay Store address** (an eBay address only), and **Product meta a template may show** (one key a line; only the keys listed here can be shown).
- **Limits**: **Products bulk pushes may queue a day (50 to 20,000)**, 2,000 unless you change it, and **Check with eBay presses a day (0 to 200)**. Every TCGiant shop shares one daily allowance of eBay calls; these keep one shop from using everyone's day.

---

## Importing Listings Sent With a Template

With **Overwrite Description** on, a listing sent with a template brings back only your description when it is imported, not the template around it. A listing never sent with a template imports exactly as before.

---

## Exporting and Importing

**Export JSON** on the Templates list saves a template as a file. **Import a template file** brings one in as a draft.

---

## Coming from WP-Lister

**Switching from WP-Lister** turns a WP-Lister listing template into a TCGiant draft. Upload the zip WP-Lister's Download link makes, pick a template folder on this site, or paste its HTML, CSS and settings (config.json). Nothing in it is run. A report says what was converted, what TCGiant does not do, and what to look at.

Your eBay listings keep WP-Lister's design until each is pushed from TCGiant Sync. In WP-Lister, turn off its order creation and its stock sync, so orders are not imported twice and stock is not sent twice. While they are on, a notice reminds you.

---

## Next Steps

- **[Push to eBay](Push-to-eBay)** - Push products with their template
- **[eBay Price](eBay-Price)** - Sell at a different price on eBay
