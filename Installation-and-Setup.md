# Installation and Setup

This page takes you from installing the plugin to running your first import.

---

## 1. Requirements

| Requirement | Minimum Version |
|---|---|
| WordPress | 5.8+ (tested up to 7.1) |
| WooCommerce | 5.0+ (tested up to 11.2) |
| PHP | 7.4+ |
| eBay Account | An active seller account |

TCGiant Sync declares compatibility with WooCommerce's High-Performance Order Storage (HPOS).

To push products to eBay, your seller account needs eBay **Business Policies** (shipping, returns, payment). Most accounts have them; if yours does not, enroll at [bizpolicy.ebay.com](https://bizpolicy.ebay.com).

---

## 2. Installing the Plugin

### From GitHub

1. Go to the [latest release](https://github.com/SurefireStudios/TCGiant-Sync/releases/latest).
2. Download the `tcgiant-sync-<version>.zip` file attached to it (for example `tcgiant-sync-3.30.0.zip`).
3. In your WordPress admin, go to **Plugins -> Add New -> Upload Plugin**.
4. Select the zip file and click **Install Now**, then **Activate**.

### Updates

Once installed, new versions appear on your **Plugins** screen like any other plugin's, and update in one click.

After activation you'll see a **TCGiant Sync** menu in the WordPress sidebar, with **Dashboard**, **Import from eBay**, **Listings**, **Stock Review**, **Image Cleanup**, **Push to eBay**, **Listing Templates**, **Settings** and **Logs**.

---

## 3. Connecting to eBay

TCGiant Sync uses eBay's official OAuth 2.0 sign-in, by way of the TCGiant relay. The eBay developer keys stay on the relay and never reach your site. Your shop's eBay tokens are stored in your WordPress database with the plugin's other settings, and are never shown on the plugin's screens.

1. Go to **TCGiant Sync -> Settings**.
2. In the **eBay Connection** panel, click **Connect to eBay**.
3. Sign in to eBay with the seller account you want to sync, and agree to give the plugin access.
4. You are sent back to your WordPress admin.

The **Setup Wizard** (Connect, Import, Export, Done) walks through the same steps and asks for your **eBay Marketplace** and **Sync Interval**.

### Choosing your eBay site

If you sell on an eBay site other than the US one (UK, Canada, Australia, Germany, France, Italy or Spain):

1. Go to **TCGiant Sync -> Settings -> Import Settings -> General**.
2. Set **Primary eBay Marketplace**.
3. Click **Save Import Settings**.

It decides which eBay site and currency you push to. If it was never set, the plugin fills it in from your listings.

---

## 4. Before Your First Import

Everything here is under **TCGiant Sync -> Settings -> Import Settings**. You can leave it all as it is and import everything.

- **Import listings from** (Import Filters): **All eBay sites**, or only your Primary eBay Marketplace. Choose the second if copies of your listings appear on other eBay sites.
- **eBay Custom Store Categories to Import** / **eBay Standard Categories to Import**: tick categories to import only those.
- **Import eBay auctions**: off unless you turn it on. See [Import from eBay](Import-from-eBay#auctions).
- **Data Mapping (Re-imports)**: which side wins when a product already in WooCommerce is read again from eBay.

| Setting | Default | What It Does |
|---|---|---|
| Overwrite Title | No | Keep your WooCommerce title, or let eBay's title win |
| Overwrite Description | No | Keep your WooCommerce description, or let eBay's win |
| Overwrite Price | Yes | Take eBay's price changes (see [eBay Price](eBay-Price) for how this works with an eBay price) |
| Overwrite Images | No | Keep your WooCommerce images, or download eBay's again |
| Overwrite Categories & Tags | No | Keep your WooCommerce categories, or map them from eBay again |
| Overwrite Attributes | No | Replace plain attributes with eBay's item specifics of the same name |
| Overwrite Weight & Dimensions | Yes | Take weight and dimensions from eBay |

Global attributes you set in WooCommerce are never overwritten, whatever these say.

Click **Save Import Settings**, then go to [Import from eBay](Import-from-eBay).

---

## 5. Activating Your License (Pro)

1. Go to **TCGiant Sync -> Settings**.
2. In **License Status**, enter your license key and click **Activate**.

Pro removes the 50-product import limit and adds priority support. Everything else works the same on the free tier: see [Free vs Pro](Home#free-vs-pro).

---

## Next Steps

- **[Import from eBay](Import-from-eBay)** - Pull your listings into WooCommerce
- **[Push to eBay](Push-to-eBay)** - Create eBay listings from WooCommerce products
- **[Settings and Data Mapping](Settings-and-Data-Mapping)** - Every setting, section by section
