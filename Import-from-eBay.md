# Import from eBay

Import turns your active eBay listings into WooCommerce products, with titles, descriptions, images, prices, stock, item specifics, variations, weight, dimensions and categories, and keeps them current.

---

## How It Works

```
eBay listings -> read by the plugin -> WooCommerce products created or updated
```

Each eBay listing is matched to a WooCommerce product by its eBay item number. If the product already exists, it is updated by your [Data Mapping](Settings-and-Data-Mapping#data-mapping-re-imports) rules. If it is new, it is created, up to the free limit of 50 active products (no limit on Pro).

There are two kinds of sync:

- **Full sync**: reads every listing on your eBay account, 200 at a time. **Fetch Inventory** starts one, and one runs every week.
- **Delta sync**: asks eBay only what has changed. It runs on your **Auto-Sync Interval**.

---

## The Import from eBay Screen

**TCGiant Sync -> Import from eBay** shows the **Sync Status**, your **Import Usage** and these **Operations**:

| Operation | What it does |
|---|---|
| **Fetch Inventory** | Starts a full sync. While a full sync is still reading your listings or importing them, it is refused with a notice instead of starting again. |
| **Clean Sold Items** (**Prune Inventory**) | Reads your eBay store again, then checks with eBay each product whose listing it did not find, and settles it. See [Inventory pruning](#inventory-pruning). |
| **Process Queue** | Runs pending background jobs now instead of waiting for WordPress cron. |
| **Sync Specific Items** | Syncs a comma-separated list of eBay item numbers now. Tick **Re-sync images only (skip product data)** to download only their photos again. |
| **Emergency Stop** | Cancels all pending and scheduled sync jobs. |

**Resume Import** appears on this screen and on the Dashboard when a full sync has stopped part way, by hand or by an error. It carries on from where the sync stopped and keeps the listings it had queued.

You can leave the page while a sync runs: it works in the background.

---

## Scheduled Syncs

Set the **Auto-Sync Interval** in **Settings -> Import Settings -> Scheduling**:

- **Disabled (Manual Only)**
- **Every 15 Minutes**
- **Hourly** (the default)
- **Twice Daily**
- **Daily**

Scheduling is available on the free tier and on Pro.

Each run is a delta sync. A full sync also runs once a week, to catch anything a delta could not see, such as a listing that ended while your site was unreachable. While the interval is **Disabled (Manual Only)**, neither runs: only the syncs you start yourself.

A full sync of a large catalogue carries on across as many requests as it needs. If your host stops it part way, it carries on by itself within about five minutes, from the listing it stopped at. It finishes when its last page is read and its last queued import has run, and the delta sync then carries on from when the full sync began, so a sale made while it ran is still read.

> **Tip:** WordPress cron runs when your site has visitors. On a site with very little traffic, ask your host to set up a server cron job that calls `wp-cron.php` every few minutes.

---

## Inventory Pruning

From 3.30.0, inventory pruning runs once after every full sync that finishes on its own and reads all your eBay listings cleanly. On most shops that is after the weekly full sync.

It looks at each eBay-linked product whose listing the full sync did not see, and asks eBay about it:

- Stock is only ever lowered, never raised, to what the listing has left, live or ended.
- A listing eBay no longer has, or won't describe, is marked ended, with its stock unchanged.
- A sold-out product goes to the trash only if **Remove products when their eBay listing sells out?** is Yes (the default). Never a product you pushed from WooCommerce, and never one in your **Preserve Categories (Do Not Trash)**.

Its limits:

- About 300 eBay calls an hour, and no more than about 7,500 per full sync.
- If more than 20% of your eBay-linked products would need checking, it changes nothing at all.
- After a full sync that had to be finished by the Dashboard or the hourly sync (its last import was cut off), or one that read your listings more than eight days ago, it waits for the next full sync that finishes on its own.

Its first run may settle many products whose listings ended while nothing was watching. **TCGiant Sync -> Logs** says what it did.

---

## Which Listings Are Imported

All of these are in **Settings -> Import Settings -> Import Filters** unless noted.

### Import listings from

**All eBay sites** (the default), or **Only eBay ..., my Primary eBay Marketplace**. If copies of your listings appear on eBay.co.uk, eBay.de and other sites (by hand, or through a service that copies them), choose the second. Listings, sales and orders from other eBay sites are then left alone.

Products already imported from other sites keep syncing until you remove them: [Stock Review](Listings-and-Stock-Review#stock-review) lists them and can move them to the trash.

### Categories

- **eBay Custom Store Categories to Import**: your eBay Store's own categories.
- **eBay Standard Categories to Import**: eBay's categories. Ticking a coin parent category such as Coins: US imports the listings in every subcategory under it.
- **WooCommerce Sync Categories**: which WooCommerce categories send stock updates to eBay when something sells. Leave it empty for all.

While you import only some categories, the plugin remembers each listing's categories from the weekly full sync and from eBay's answers. A changed listing outside your categories is then skipped without an eBay call. A listing you move into one of your categories on eBay is imported at the next full sync, or straight away with **Fetch Inventory**.

### Auctions

**Import eBay auctions** is off for new shops. While it is off, auctions you start on eBay do not become products. While it is on, they are imported.

Either way, a product linked to a running auction cannot be bought on your website. Where **Add to cart** would be, it shows the opening bid, or the current bid once someone has bid, with a link to the auction. Its website price is the opening bid.

---

## What Gets Imported

| eBay Field | WooCommerce Field | Notes |
|---|---|---|
| Title | Product Name | **Overwrite Title** |
| Description | Product Description | **Overwrite Description**. A listing sent with a [template](Templates) brings back only your description, not the template around it |
| Price | Regular Price | **Overwrite Price**. Sale prices from eBay's markdowns become a WooCommerce sale price. See [eBay Price](eBay-Price) |
| Quantity | Stock Quantity | Follows eBay; an ended listing can only lower it |
| Photos | Product Images | **Overwrite Images**, **Imported Image Size** |
| Item Specifics | Product Attributes | **Overwrite Attributes**; global attributes are never overwritten |
| Variations | WooCommerce Variations | Variable products |
| Categories | WooCommerce Categories | **Overwrite Categories & Tags** |
| SKU | Product SKU or Bin Location | **eBay SKU Maps To**, **SKU Format (Fallback)** |
| Weight and package size | Product Weight and Dimensions | **Overwrite Weight & Dimensions**, in the listing's own units |
| Shipping | Product meta | The listing's shipping policy and first domestic service, recorded for your own code; shown on the product's eBay tab |

An imported listing's category, condition, business policies, location and handling time are also recorded, so that an Update from WooCommerce can leave them as they are on eBay. See [Push to eBay](Push-to-eBay#updating-a-listing-imported-from-ebay).

---

## Duplicates and Relists

- Each product is tied to its eBay item number, so a listing read again updates its product instead of creating another.
- A listing you relist on eBay moves its product on to the new listing, rather than becoming a second product.
- A push that your server stopped after eBay had made the listing no longer leaves a copy: the next sync reads the note the push left on the listing (eBay's ApplicationData field, which buyers do not see) and links the listing to its product. This works for listings pushed from 3.28.7 on.
- Before 3.28.0, relisting on eBay could create a second product. **Look for products that may be the same item twice** on [Stock Review](Listings-and-Stock-Review#stock-review) finds such pairs.

---

## When eBay Listings End

- A listing that **sold out**: its product's stock is lowered to what eBay says is left. With **Remove products when their eBay listing sells out?** on (the default), the product moves to the trash.
- A listing that **ended without selling everything**, or that you ended yourself: the product stays, with the stock that was unsold.
- Products you pushed from WooCommerce are never removed, and neither is anything in **Preserve Categories (Do Not Trash)**. A preserved product stays linked to its listing, so it can be relisted.

An ended listing can only lower your website stock, never raise it, so an item sold on your website does not go back on sale.

---

## Sales and Stock

- **An eBay sale** of a linked product gets its own stock check within minutes, which can only lower your website stock.
- **A website sale**, refund, cancellation or stock edit is sent to the linked eBay listing while **Send website stock changes to eBay?** is Yes. The listing is read first, so eBay is never sent more than it already shows. At 0, the listing is ended if **Auto-end listing when stock reaches 0?** is Yes (the default).

## Orders

With **Import eBay orders into WooCommerce?** on (it is off unless you turn it on), eBay orders are imported as WooCommerce orders every 15 minutes. When you mark one **Completed**, its tracking number goes back to eBay.

---

## Large Catalogues and eBay Calls

- eBay limits how many calls an account can make. When eBay answers that its limit has been reached, the sync waits and tries again. Progress is kept.
- Every TCGiant shop shares one daily allowance of eBay calls. Past 80% of it, hand edits and imports wait until just after midnight UTC; sales and changes to 0 still go.
- The plugin saves calls where it can: a monthly renewal of a Good 'Til Cancelled listing that changed nothing else costs no call, and a shop that imports only some categories skips changed listings outside them without asking eBay.
- Import only the categories and eBay site you need, and check **TCGiant Sync -> Logs** to follow a large import.

---

## Shipping: eBay vs WooCommerce

The plugin does not change your WooCommerce shipping zones or methods. You can charge shipping on eBay and offer something else on your website.

**Add eBay Shipping Cost to Product Price** (off by default) adds a listing's flat-rate shipping cost to the imported price; calculated and free shipping are left out. A push takes that shipping off again before it sends the price to eBay.

---

## Next Steps

- **[Push to eBay](Push-to-eBay)** - List WooCommerce products on eBay
- **[Settings and Data Mapping](Settings-and-Data-Mapping)** - Every setting
- **[Troubleshooting and Logs](Troubleshooting-and-Logs)** - Diagnose import issues
