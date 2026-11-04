# Settings and Data Mapping

This page covers **TCGiant Sync -> Settings**, section by section, in the order the screen shows them. The Settings screen has two forms: **Import Settings** (saved with **Save Import Settings**) and **Push to eBay Settings** (saved with **Save Export Settings**). Each form changes only its own settings.

Listing template settings are on their own screen: see [Templates](Templates#template-settings).

---

## eBay Connection

| Setting | Description |
|---|---|
| **Connect to eBay** | Connects your eBay seller account through eBay's OAuth sign-in. |
| **Disconnect** | Disconnects from eBay. Your products stay in WooCommerce. |

The panel also has **Test connection**, for when connecting fails, and **Reset connection** for a connection stuck part way.

---

## License Status

Shows **Free Tier (Max 50 Products)** or **Pro License Active**. Enter a license key and press **Activate**, or **Deactivate** a Pro license. Pro removes the 50-product import limit and adds priority support.

---

## Import Settings

### General

| Setting | Description |
|---|---|
| **Primary eBay Marketplace** | The eBay site where your listings are managed: United States, United Kingdom, Canada, Australia, Germany, France, Italy or Spain. It also sets the country, currency and site used when pushing. |
| **Saved Custom Categories** | eBay category IDs to offer in the category lists, one a line (`ID` or `ID: Label`). |

### Import Filters

| Setting | Default | Description |
|---|---|---|
| **Import listings from** | All eBay sites | Or only your Primary eBay Marketplace. See [Import from eBay](Import-from-eBay#import-listings-from). |
| **eBay Custom Store Categories to Import** | All | Load your eBay Store's categories, then tick the ones to import. |
| **eBay Standard Categories to Import** | All | Tick eBay categories to import only those. A category marked (retired) imports nothing: tick the category it points to instead. |
| **WooCommerce Sync Categories** | All | Which WooCommerce categories send stock updates to eBay when something sells. |
| **Import Item Specifics as Product Tags** | No | Also adds every eBay item specific as a product tag. |
| **Add eBay Shipping Cost to Product Price** | No | Adds a listing's flat-rate shipping cost to the imported price. |
| **Import eBay auctions** | No (off for new shops) | Auctions you start on eBay become products only while this is on. A product on a running auction cannot be bought on your website either way. |
| **eBay SKU Maps To** | Product SKU | **Product SKU**, **Bin Location (Custom Field)**, or **Both**. |
| **SKU Format (Fallback)** | Item Number Only | For a listing with no SKU, UPC or EAN: the item number, with or without an `EBAY-` prefix. |
| **Preserve Categories (Do Not Trash)** | None | Products in these WooCommerce categories are never moved to the trash. When their listing ends, stock is lowered to what eBay says is left, never raised, and they stay linked so the listing can be relisted. |

### Scheduling

| Setting | Default | Description |
|---|---|---|
| **Auto-Sync Interval** | Hourly | **Disabled (Manual Only)**, **Every 15 Minutes**, **Hourly**, **Twice Daily** or **Daily**. The weekly full sync runs too, unless this is Disabled. Available on Free and Pro. |
| **Host listing images on eBay?** | No | Uploads your photos to eBay instead of pointing eBay at your site. Needed if your site is password-protected, behind bot protection, or may change domain. |
| **Imported Image Size** | Original | **Original**, **Large (1200px)**, **Medium (800px, recommended)** or **Small (600px)**. Only affects photos downloaded from now on. |
| **Log Detail** | Everything | **Everything**, **Warnings and errors only** or **Errors only**. |
| **Send website stock changes to eBay?** | Yes (see below) | A website sale, cancelled order, or stock edit by hand, import or another plugin updates the linked eBay listing. |
| **Take eBay sales off stock for products not linked to a listing?** | No | For products an eBay sale matches by SKU that are not linked to a listing. Linked products follow eBay whatever this says. |
| **Check stock against eBay weekly?** | Yes | Compares your stock with eBay once a week and writes anything that disagrees to the log. It only reports. |
| **Import eBay orders into WooCommerce?** | No | Imports eBay orders as WooCommerce orders every 15 minutes. Tracking numbers go back to eBay when you mark an order Completed. |
| **Auto-end listing when stock reaches 0?** | Yes | Yes ends the eBay listing at 0. No keeps it live at 0, hidden from search, using eBay's Out-of-Stock control (turn that on in eBay's selling preferences). |
| **Disable background image localization?** | No | Keeps product images as eBay-hosted addresses instead of downloading them. |
| **Remove products when their eBay listing sells out?** | Yes | Moves a product to the trash once its listing has sold out. A listing that ran out or that you ended keeps its product. Products you pushed, and Preserve Categories, are never removed. |
| **Auto-relist ended listings?** | No | Relists ended listings that still have stock, up to 50 a day. See [Auto-Relist](Listings-and-Stock-Review#auto-relist). |

**Send website stock changes to eBay?** is on for most shops. It stays off on a site that had WP-Lister for eBay active when it updated to 3.28.0, because two plugins sending stock to the same listings overwrite each other's quantities. To use TCGiant Sync's, turn off WP-Lister's stock sync, then set this to Yes. Turn it off only if something else keeps your eBay quantities up to date: with it off, an item sold on your website stays for sale on eBay.

### Data Mapping (Re-imports)

These decide what happens when a product already in WooCommerce is read again from eBay. They don't affect the first import, which fills in every field.

| Setting | Default | Yes (eBay wins) | No (WooCommerce wins) |
|---|---|---|---|
| **Overwrite Title** | No | Title updated from eBay | Your title is kept |
| **Overwrite Description** | No | Description pulled from eBay | Your description is kept |
| **Overwrite Price** | Yes | eBay's price changes come in (see [eBay Price](eBay-Price#imports-and-overwrite-price)) | You set your website price yourself |
| **Overwrite Images** | No | Images downloaded from eBay again | Your images are kept |
| **Overwrite Categories & Tags** | No | Categories mapped from eBay again | Your categories are kept |
| **Overwrite Attributes** | No | Plain attributes replaced by eBay's item specifics of the same name | Your attributes are kept |
| **Overwrite Weight & Dimensions** | Yes | Weight and dimensions from eBay | Your values are kept |

Global attributes you set in WooCommerce are never overwritten, whatever these say.

### When This Plugin Is Deleted

**Also delete the settings and eBay links?** Your products and orders are never deleted either way. Yes removes the plugin's own records when you delete it: your settings, the eBay connection, your listing templates and blocks, each product's eBay-only description, and the links saying which product came from which listing. Leave it on No if you might reinstall, because those links cannot be rebuilt.

---

## Push to eBay Settings

These apply to products pushed to eBay unless the product sets its own on its **eBay Listing** tab.

| Setting | Description |
|---|---|
| **Default eBay Category** | The category for new listings. Choose from the list, with **Browse eBay Categories**, or type a category ID. |
| **Condition Type**, **Professional Grader**, **Grade**, **Card / Coin Condition** | The default condition for Trading Cards and Coins: Graded (grader, grade and optional certification number) or Ungraded. A default card condition eBay doesn't accept in a card's category is sent as its equivalent there, and the log says so. |
| **Legacy Condition** | Used for categories that do not take card or coin condition descriptors. |
| **Item Location**, **Postal Code** | Where items ship from. Required by eBay. |
| **Business Policies** | Your default shipping, return and payment policies. Press **Fetch / Refresh Policies from eBay** to load them, and again after changing them on eBay. |
| **Default Listing Type & Duration** | Fixed Price (Good 'Til Cancelled) or Auction (a set number of days). |
| **Quantity When Stock Is Not Tracked** | The quantity sent for products with WooCommerce stock management off. Products that track stock always list their real quantity. |
| **eBay Price** | A price rule for products without an eBay price of their own. See [eBay Price](eBay-Price#the-ebay-price-rule). |
| **eBay Prices Include Tax** | **No** (default), **Auto** or **Yes**. See [eBay Price](eBay-Price#ebay-prices-include-tax). |
| **Send Package Weight and Size to eBay?** | Sends each product's weight and dimensions, converted to the eBay site's units. Off by default; turn it on if your shipping policy calculates postage by weight. |
| **Best Offer** | **Enable Best Offer on new listings**, with **Auto-Accept at** and **Auto-Decline below** thresholds (a decimal such as 0.95 for a share of the price, or an amount). New fixed-price listings of products that use your defaults only; never imported listings or listings with variations. |
| **GPSR Compliance, EU Product Safety** | **Manufacturer Name**, **Manufacturer Address** and **EU Responsible Person (if different)**, sent on new listings and on Updates of listings you pushed. eBay takes up to 100 characters for a name and 180 for the address. |

Products imported from eBay keep their own category, condition, business policies, location and handling time when you Update them: these defaults go to them only if you tick **Send my shop defaults** on the product. See [Push to eBay](Push-to-eBay#updating-a-listing-imported-from-ebay).

---

## Next Steps

- **[Import from eBay](Import-from-eBay)** - Start pulling your listings
- **[Push to eBay](Push-to-eBay)** - Create eBay listings from WooCommerce
- **[Troubleshooting and Logs](Troubleshooting-and-Logs)** - Diagnose any issues
