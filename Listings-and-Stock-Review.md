# Listings and Stock Review

Three screens help you manage what is on eBay and put right what has drifted: **Listings**, **Stock Review** and **Image Cleanup**. This page also covers **Auto-Relist**.

---

## The Listings Screen

**TCGiant Sync -> Listings** shows every product linked to an eBay listing, whether you imported it or pushed it.

### Views

- **All**
- **Active** - live on eBay.
- **Ended** - over on eBay, and still in stock on your website (or on backorder).
- **Sold** - over on eBay, and out of stock on your website.

An ended listing says how it ended, under its status: sold on eBay, out of stock on your website, ended by you, ended unsold, or how many of a listing of several sold, such as "2 of 5 sold on eBay".

### Columns

**Product**, **eBay Item ID**, **Type**, **Origin**, **Status**, **Price**, **Qty**, **Listed** (the date eBay started the listing), **Ends / Ended** and **Last Synced**.

### Origin

The **Origin** column says who made each listing:

- **Imported** - imported from eBay, or linked to a listing made on eBay. An Update leaves the listing's own eBay details as they are.
- **Pushed** - pushed from here. An Update sends your shop defaults where the product sets nothing of its own.
- **Not known yet** - its next Update asks eBay, with one call, when the listing started, and goes by that. Until then it is treated as imported.

It also says what the listing's Updates send: your shop defaults, or eBay's own values, by the product's own choice or by who made it.

The origin filter, beside the type filter, lists products by the same: **Imported from eBay**, **Pushed from here**, **Not known yet**, **Judged imported, with a push from here on record** and the rest.

### Bulk actions

Tick listings and choose from **Bulk Actions**:

- **Push to eBay**
- **Check push settings only (eBay is not asked)**
- **End Listing**
- **Relist** (not on the Sold view: nothing there has stock to sell)
- **Change listing format** (fixed price or auction, and duration)
- **What an Update sends eBay**:
  - **Send my shop defaults to eBay on Update**
  - **Keep each listing's own eBay values on Update**
  - **Decide by who made the listing**

The last three send nothing to eBay: each listing gets the choice at its next Update. The same three are on WooCommerce's Products list.

**Apply to all ... matching listings, not just this page** applies a bulk action to every listing your filters match.

A Relist of every matching listing takes only ended listings that still have stock.

---

## Auto-Relist

**Auto-relist ended listings?** (**Settings -> Import Settings -> Scheduling**) is off unless you turn it on.

When on, it relists ended eBay listings during the daily maintenance run (3 AM) if their WooCommerce stock is still above 0:

- Up to 50 a day, each costing 2 eBay calls and eBay's usual fees for a relist.
- It checks each ended listing with eBay first.
- Listings that sold stay ended.
- A listing you end with **End Listing** in TCGiant Sync stays ended (from 3.28.3 on), and so does one you ended in Seller Hub while your website still had stock (from 3.28.5 on). The Listings screen says "Ended by you" for it, and you can still relist it yourself.
- Listings it could not relist take their turn behind the others: listings it has not tried go first, then the ones it tried longest ago.
- It does not run on a staging copy of your site.

---

## Stock Review

**TCGiant Sync -> Stock Review** lists what needs your decision. Each list appears only when it has something on it. Nothing on this screen changes until you press its button.

| List | What to do |
|---|---|
| **Products sold out on eBay and still here** | **Move them to the trash**. Products you pushed yourself and products in your Preserve Categories are not listed. Shown only while **Remove products when their eBay listing sells out?** is Yes |
| Products that ended out of stock before 3.27.0 | Check each one: those versions kept no record of what sold on eBay. Each has its Edit link, a link to its eBay listing and a Trash link |
| Products imported from other eBay sites | **Move them to the trash**, if you import only your Primary eBay Marketplace. Their eBay listings are not changed |
| Products whose stock may have been put back after an ended listing | **Set ticked products to 0**, or **Keep their stock - it is real** |
| Stock changes that never reached eBay | Check each listing in Seller Hub. **Clear this list** clears the list only |
| eBay listings to check by hand | Each says why it is there and what to do next |
| **Look for products that may be the same item twice** | Lists pairs among the relists the sync has recorded, the newest 20,000 at a time (**Look further back** for older ones). Nothing changes from the list: which to keep is yours to decide |

---

## Image Cleanup

**TCGiant Sync -> Image Cleanup** frees disk space taken by photos the plugin downloaded. Each part checks first, without deleting anything, and removes in the background only when you press its button.

- **Photos of deleted products** - photos left behind by products deleted before 3.27.4. From 3.27.4 on, the photos of a product deleted for good are removed about 15 minutes later on their own. Photos you uploaded, and photos still in use (by a product or variation, a category, a post or page, a theme's or page builder's layout, a widget, or the site's logo, icon or header) are kept. A photo another plugin keeps only by its number in a place of its own is not seen: if you use such a plugin, check before removing leftovers.
- **Old 1,536 px copies of downloaded photos** - the extra copy WordPress made of every photo downloaded at eBay's Original size before 3.27.4. Each photo and its other sizes stay. Nothing is checked or removed while a media offload plugin is active.
- **Your own photographs, and the copies downloaded over them** - restores your own product photographs where earlier versions downloaded copies over them.

---

## Next Steps

- **[Import from eBay](Import-from-eBay)** - How syncs settle ended listings
- **[Push to eBay](Push-to-eBay)** - Pushing and updating listings
- **[Troubleshooting and Logs](Troubleshooting-and-Logs)** - When something looks wrong
