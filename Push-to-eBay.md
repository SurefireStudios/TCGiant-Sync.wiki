# Push to eBay

The Push to eBay feature lets you create eBay listings directly from WooCommerce. Build your products in WordPress -- titles, descriptions, images, variations -- and push them live to eBay with one click or in bulk.

As of **v1.7.0**, the entire push workflow lives in a single **"eBay Listing"** tab on every product, with a guided step-by-step flow.

---

## Before You Start

### Prerequisites

1. **eBay Business Policies** must be enabled on your seller account. Most accounts have this already. If not, enroll at [bizpolicy.ebay.com](https://bizpolicy.ebay.com).
2. **Connect to eBay** via TCGiant Sync -> Settings (if you haven't already).

### Setting Up Business Policies

Every eBay listing needs a Shipping, Return, and Payment policy attached to it:

1. Go to **TCGiant Sync -> Settings**.
2. Scroll to the **Export Defaults** section.
3. Click **Fetch Policies** -- this pulls your existing eBay Business Policies live from your account.
4. Select a default **Shipping Policy**, **Return Policy**, and **Payment Policy** from the dropdowns.
5. Set a default **eBay Category ID** (you can override this per product).
6. Click **Save Settings**.

> **Tip:** If "Fetch Policies" shows a 403 error, your OAuth token may have been issued before the account scope was added. Go to Settings -> Reconnect to eBay, then try again.

---

## The eBay Listing Tab

Every WooCommerce product has a unified **"eBay Listing"** tab in the Product Data panel. It replaces the old "Grading & Condition" and "TCGiant Sync" tabs with a single, streamlined interface.

```
+-----------------------------------+
| eBay Listing                      |
|                                   |
| 1. Item Type                      |
|    [Trading Cards]  [Coins]       |
|                                   |
| 2. eBay Category                  |
|    [Dropdown / Browse / Suggest]  |
|                                   |
| 3. Condition                      |
|    [Graded]  [Ungraded]           |
|    Grader: [PSA]  Grade: [10]     |
|                                   |
| 4. Push to eBay                   |
|    Readiness Checklist:           |
|    + Category: US Coins (253)     |
|    + Condition: Graded - PSA 10   |
|    + Business Policies: OK        |
|    + Images: 3 photo(s)           |
|    + Title: 52/80 characters      |
|    [Push to eBay]                 |
|                                   |
| Import Sync Log (collapsed)       |
+-----------------------------------+
```

The sections use **progressive disclosure** -- Category and Condition expand automatically after you select an Item Type.

---

## Step 1: Item Type

Choose what type of item this product is by clicking one of the visual card selectors:

- **Trading Cards** -- Pokemon, MTG, Yu-Gi-Oh, Sports cards
- **Coins** -- US, World, Bullion, Paper Money

This selection determines:
- Which **grading companies** appear in Step 3 (PSA/BGS/CGC for cards vs. NGC/PCGS/ANACS for coins)
- Which **condition options** are available (Near Mint/Excellent for cards vs. Uncirculated/Fine for coins)
- Where the **category browser** starts (Toys & Hobbies for cards, Coins & Paper Money for coins)

---

## Step 2: eBay Category

Every eBay listing needs a **leaf category** (the most specific subcategory). You can set one using three methods:

### Auto-Suggest (Recommended)
Click **"Suggest Category from Title"** and eBay's Taxonomy API analyzes your product title and returns up to 5 suggested leaf categories as clickable pills. Click any pill to select it instantly.

This is the fastest way to find the right category -- eBay's AI matches your title to the correct subcategory.

### Browse eBay Categories
Click **"Browse eBay Categories"** to open an interactive drill-down browser. Navigate through eBay's category tree level by level. Leaf categories are marked with a green "leaf" badge -- click one to select it.

The browser **automatically starts at the right root** based on your Item Type:
- Coins items start at "Coins & Paper Money"
- TCG items start at "Toys & Hobbies"

### Dropdown / Custom ID
Select from the curated dropdown of common TCG and Coins categories, or choose "Custom Category ID" and enter any eBay category ID manually.

> **Tip:** The selected category name and ID are displayed below the selector (e.g., "US Coins (253)") so you always know what's set.

---

## Step 3: Condition

Choose the item's condition by clicking one of the visual card selectors:

### Graded
For professionally graded and slabbed items:

1. **Professional Grader** -- Select from the full list of eBay-recognized grading companies:
   - *Trading Cards:* PSA, BGS, SGC, CGC, CSG, HGA, KSA, GMA, MNT, TAG, ISA, RCG, PGS, AGS, Ace, DSG, Majesty, GRAAD, Arena Club, AiGrading
   - *Coins:* NGC, PCGS, ANACS, ICG, SEGS, PCI, NNC, ACG, GCDF, DCAM, HCGS, INB, ASA, CCG, PNAC, CSNS
2. **Grade** -- Select the numeric grade (PSA 1-10, Sheldon 1-70, etc.)
3. **Cert Number** (optional) -- Enter the certification/slab number from the grading company

### Ungraded
For raw items that haven't been professionally graded:

- *Trading Cards:* Near Mint or Better, Excellent, Very Good, Good, Fair, Poor
- *Coins:* Uncirculated, Extremely Fine to AU, Fine to Very Fine, Below Fine

---

## Step 4: Push to eBay

### Readiness Checklist

Before pushing, the readiness checklist automatically validates your listing:

| Check | What It Validates |
|---|---|
| **Category** | A leaf category is set and matches the item type |
| **Condition** | Condition type is set; for graded items, grader and grade are filled |
| **Business Policies** | Shipping, Return, and Payment policies are configured in Settings |
| **Images** | Product has at least one photo (eBay requires this) |
| **Title** | Title is within eBay's 80-character limit |

When all checks pass (green checkmarks), click **"Push to eBay"**. If any check fails (red X), fix the issue in the relevant step above.

### Push vs Update

- **New products** (no eBay Item ID) -- Creates a new eBay listing via `AddItem`
- **Existing products** (already has an eBay Item ID) -- Updates the existing listing via `ReviseItem`. The button text changes to "Update eBay Listing" automatically.

### Clear Error

If a push fails, the error message appears at the top of the tab with a **"Clear Error"** button. Click it to dismiss the error and retry after fixing the issue.

---

## Pushing in Bulk

For larger batches:

1. Go to **Products -> All Products**.
2. Select the products you want to push (checkboxes).
3. Open the **Bulk Actions** dropdown.
4. Select **Push to eBay**.
5. Click **Apply**.

All selected products are queued and pushed sequentially using the default Export settings.

> **Tip:** Bulk push uses Action Scheduler, which processes items in the background. You don't need to keep the page open.

You can also push individual products directly from the **Products list** using the inline "Push to eBay" / "Update" buttons in the eBay column (added in v1.6.3).

---

## Variable Products (Variations)

TCGiant Sync fully supports pushing WooCommerce Variable Products to eBay as multi-variation listings:

- Each WooCommerce variation becomes an eBay variation (e.g., Size: Small/Medium/Large).
- Variation-specific prices, stock quantities, and SKUs are all mapped correctly.
- Images are assigned to the parent listing.

---

## What Gets Pushed

| WooCommerce Field | eBay Listing Field |
|---|---|
| Product Name | Title (max 80 chars) |
| Product Description | Description (HTML) |
| Regular Price | Start Price |
| Stock Quantity | Quantity Available |
| Product Images | Gallery Photos |
| SKU | Custom Label |
| Product Attributes | Item Specifics |
| Variations | Multi-Variation Listing |
| Item Type + Condition | ConditionDescriptors (Graded/Ungraded) |
| Selected Category | PrimaryCategory |
| Business Policies | Fulfillment, Return, Payment Policy IDs |

---

## Per-Product Overrides

Every field in the eBay Listing tab overrides the global defaults from Settings for that specific product:

| Override | Where to Set |
|---|---|
| Item Type | eBay Listing tab -> Step 1 |
| eBay Category | eBay Listing tab -> Step 2 |
| Condition Type + Grader/Grade | eBay Listing tab -> Step 3 |

Global defaults (Business Policies, Location, Postal Code) are configured in **TCGiant Sync -> Settings -> Export Defaults**.

---

## Next Steps

- **[Import from eBay](Import-from-eBay)** -- Pull eBay listings into WooCommerce
- **[Settings and Data Mapping](Settings-and-Data-Mapping)** -- Configure export defaults and policies
- **[Troubleshooting and Logs](Troubleshooting-and-Logs)** -- Diagnose push errors
