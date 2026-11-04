# Welcome to the TCGiant Sync Wiki

**TCGiant Sync** connects a WooCommerce shop to an eBay seller account and keeps the two in step, in both directions. Import your eBay listings into WooCommerce, push WooCommerce products to eBay as live listings, and keep stock in line whichever side sells.

It grew up serving trading card and coin sellers, so it knows graders, grades and eBay's card and coin categories. The **All Other** item type lists anything else, with eBay's plain conditions.

This wiki describes **TCGiant Sync 3.30.0**. Names in **bold** are the names the plugin's own screens use.

---

## Quick Start

1. **Install the plugin** -> [Installation and Setup](Installation-and-Setup)
2. **Connect your eBay account** -> **TCGiant Sync -> Settings -> Connect to eBay**
3. **Import your listings** -> [Import from eBay](Import-from-eBay)
4. **Optional: push products to eBay** -> [Push to eBay](Push-to-eBay)
5. **Optional: design your eBay descriptions** -> [Templates](Templates)

From then on the scheduled sync keeps both sides current (hourly unless you change it).

---

## Documentation

### Getting Started
- **[Installation and Setup](Installation-and-Setup)**
  *Requirements, installing, connecting to eBay, the setup wizard and your first import.*

### Core Workflows
- **[Import from eBay](Import-from-eBay)**
  *Fetch Inventory, the hourly and weekly syncs, inventory pruning, which eBay site and categories to import, auctions, orders, and what happens when a listing ends.*
- **[Push to eBay](Push-to-eBay)**
  *The product's eBay Listing tab, Verify, bulk push, Updates of imported listings, eBay Motors Parts & Accessories, Best Offer and GPSR, and the checks made before anything reaches eBay.*
- **[Templates](Templates)**
  *eBay listing templates: the starters, the editor, placeholders, the preview, choosing a template, and eBay's content rules.*
- **[eBay Price](eBay-Price)**
  *A separate eBay price per product or variation, the eBay price rule, and "eBay Prices Include Tax".*
- **[Listings and Stock Review](Listings-and-Stock-Review)**
  *The Listings screen, Stock Review, Image Cleanup and Auto-Relist.*

### Reference
- **[Settings and Data Mapping](Settings-and-Data-Mapping)**
  *Every setting on the Settings screen, section by section.*
- **[Changelog](Changelog)**
  *Where the release notes are.*

### Support
- **[Troubleshooting and Logs](Troubleshooting-and-Logs)**
  *The activity log, System Health, staging copies, common push refusals, and contacting support.*

---

## Recent additions

- **3.30.0** - A full sync now always finishes, and inventory pruning runs after a full sync that reads all your listings cleanly. See [Import from eBay](Import-from-eBay#inventory-pruning).
- **3.29.0 to 3.29.2** - A separate eBay price and the eBay price rule ([eBay Price](eBay-Price)); choosing in bulk whether Updates send your shop defaults ([Listings and Stock Review](Listings-and-Stock-Review)); Suggest Category asks eBay about your whole title; pushes stopped before eBay for business policies eBay keeps for motor vehicles only.
- **3.28.x** - Website stock changes reach eBay; eBay Motors Parts & Accessories; Best Offer and GPSR defaults reach eBay; Updates of imported listings keep eBay's own details; the Sold view; Auto-Relist fixes; trading card categories by eBay's own IDs.
- **3.27.8** - eBay listing templates ([Templates](Templates)).
- **3.27.5** - **Import listings from**: import only the listings on your own eBay site.

The full notes for every release are on [GitHub Releases](https://github.com/SurefireStudios/TCGiant-Sync/releases).

---

## Free vs Pro

| | Free | Pro |
|---|---|---|
| Import from eBay | Up to 50 active synced products | Unlimited |
| Push to eBay | Yes | Yes |
| Scheduled sync, weekly full sync, order import | Yes | Yes |
| Listing templates, eBay price, stock sync | Yes | Yes |
| Priority support | No | Yes |

The free limit applies to importing: once 50 synced products are active, new listings are not imported until you upgrade or some leave. Upgrade at [tcgiant.com/pro](https://tcgiant.com/pro).
