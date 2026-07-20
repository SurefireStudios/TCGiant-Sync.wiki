# Changelog

## v1.7.4 - 2026-07-20

**Image Overwrite, Gallery Merge & Large Store Import Fixes**

### Fixes
- **Image overwrite now works on re-syncs** — when "Overwrite Images" is enabled, the URL-hash dedup optimization is bypassed so images are always re-downloaded from eBay, even if the URLs haven't changed.
- **Gallery images no longer lost during re-syncs** — preserved images from smart clearing are now correctly merged with newly downloaded images instead of being silently overwritten by the first download batch.
- **Full syncs now capture all GTC listings** — the EndTime scan window was expanded from 120 days to ~10 years, resolving an issue where stores with 13,000+ items would only import ~1,200 items due to eBay's Good 'Til Cancelled renewal date distribution.

### Performance
- GetSellerList page size increased from 100 to 200 (eBay's max with DetailLevel=ReturnAll), halving API calls for large store imports.
- Image download batch size increased from 2 to 5 per job, reducing Action Scheduler overhead and gallery state fragmentation.

---

## v1.7.3 - 2026-07-18

**Large Store Image Reliability**

### Improvements
- **URL-hash dedup** — on re-syncs, image URLs are hashed and compared against the previous sync. If images haven't changed, the download is skipped entirely. A 7,000-item re-sync where 95% of images are unchanged now skips ~6,650 unnecessary downloads.
- **Smart failure classification** — permanent image failures (HTTP 404, 403, 410, expired eBay URLs) are no longer retried. Only transient failures (timeouts, 5xx, DNS errors) trigger the 60-second auto-retry. Permanent failures are logged with a `[PERMANENT]` label for easy identification.
- **Per-image source URL dedup** — each downloaded image stores its eBay source URL. Before re-downloading, the plugin checks if an attachment with the same source URL is already attached to the product and reuses it instead.
- **Smart image clearing** — when `overwrite_images` is on, only attachments whose source URL is no longer in the incoming set are deleted. Unchanged images are preserved and reused, dramatically reducing disk churn on large re-syncs.
- Image status tracking now includes `skipped_existing` and `failed_permanent` counters for better diagnostics.
- Completion log now shows reuse count (e.g., "all images processed successfully (3 reused)").

---

## v1.7.2 - 2026-07-18

**Image Import Reliability & Sync Specific Items**

### Features
- **Chunked image downloads** — images are now processed in batches of 2 to prevent PHP execution timeouts on products with many variant photos.
- **Variation-specific images** — eBay variation pictures are now imported and assigned to the correct WooCommerce variation thumbnail.
- **Sync Specific Items** — new tool on the Import page to sync individual eBay Item IDs without running a full catalog scan.
- **Re-sync images only** — checkbox option to re-download images for specific products without touching title, price, or stock data.
- **Auto-retry failed images** — transient network failures get a single automatic retry after 60 seconds.

### Improvements
- Image error logs now include the product ID, variation ID, and the full URL that failed.
- Per-product image status tracking (`_tcgiant_image_status` meta) records expected vs actual download counts.
- HTTP timeout for image downloads capped at 30s (down from 300s default) to prevent queue stalls.
- Memory limit bumped during image processing via `wp_raise_memory_limit('image')`.

### Fixes
- Emergency Stop now also cancels pending image download chains.
- Starting a new sync clears leftover image download jobs from previous runs.

---

## v1.7.1 - 2026-07-17

**International Marketplace Fixes**

- Export Country, Currency, and Site XML tags now derive from the selected marketplace instead of hardcoded US/USD.
- Full sync inline processing now requires ItemSpecifics and PictureDetails before processing inline, routing incomplete items to GetItem fallback.

---

## v1.7.0 - 2026-07-17

**Unified eBay Listing Tab & Category Auto-Suggestion**

### Features
- **Unified "eBay Listing" tab** replaces the separate "Grading & Condition" and "TCGiant Sync" tabs. All export fields are now in a single panel with a guided 4-step flow.
- **Step-by-step push wizard:** Item Type -> Category -> Condition -> Push to eBay. Sections use progressive disclosure and auto-expand as you complete each step.
- **Visual card selectors** for Item Type (Trading Cards / Coins) and Condition (Graded / Ungraded) replace plain dropdowns.
- **Category auto-suggestion** via eBay's Taxonomy API. Click "Suggest Category from Title" and select from clickable suggestion pills.
- **Pre-push readiness checklist** validates category, condition, business policies, images, and title length before queuing.
- **Category browser filtering** -- Coins items start at "Coins & Paper Money" root, TCG items start at "Toys & Hobbies" root.
- **Clear Error button** to dismiss export errors and retry cleanly.

### Improvements
- Smart AJAX polling with adaptive intervals -- reduces server load on non-export pages.
- Transient caching for sync stats (30s) and static caching for category lists.
- Pre-push validation runs synchronously before queuing, preventing invalid listings from entering the export queue.
- All icons use WordPress Dashicons instead of emoji for reliable cross-platform rendering.

### Fixes
- Grader and grade field name mismatches for item-type-specific suffixes (_tcg, _coins) now resolve correctly.
- Category-item type mismatch detection warns when a Coins category is set for a TCG item and vice versa.

---

## v1.6.3 - 2026-07-15

**Push to eBay Products Column**

- New "Push to eBay" column on the WooCommerce Products list table.
- Inline "Push to eBay" / "Update" buttons with real-time AJAX status feedback.
- eBay category, item ID link, push date, and error status visible per product.
- Red "No eBay category" warning for products that need configuration.

---

## v1.6.2 - 2026-07-15

**ConditionDescriptor Fixes**

- Resolved all Coin ConditionDescriptor errors -- correct numeric IDs for graders, grades, and ungraded conditions.
- Category browser now stores and displays the selected category name persistently.

---

## v1.6.1 - 2026-07-15

**Large Store Performance**

- Dramatically faster full syncs for stores with 10,000+ items.
- Variation items processed inline (no individual GetItem calls).
- Async image downloads prevent queue blocking.
- Reduced stagger delays for faster throughput.

---

## v1.6.0 - 2026-07-10

- Browse eBay Categories drill-down UI.
- Saved Custom Categories with name persistence.
- Coin ConditionDescriptor fix.

---

## v1.5.0 - v1.5.5 - 2026-07-08 to 2026-07-10

- eBay ConditionDescriptor support for Trading Cards & Coins (Graded/Ungraded).
- 21+ professional grading companies with correct eBay numeric IDs.
- Standard eBay Categories import filter.
- Fixed fatal errors from missing GRADERS/GRADES constants.

---

## v1.4.0 - v1.4.8 - 2026-06-18 to 2026-07-08

- Delta Sync for scheduled imports (94% API reduction).
- Item.Location and Postal Code export support.
- BIN field in WooCommerce Inventory tab.
- eBay SKU to Bin Location mapping.
- Bake eBay shipping cost into product price.
- Fix UK/metric weight & dimensions.
- Category filter fix and settings summary bar.

---

## v1.3.0 - v1.3.1 - 2026-06-16

- Import product weight & dimensions from eBay with auto unit conversion.
- Per-installation unique webhook signing keys (security).

---

## v1.2.0 - v1.2.3 - 2026-06-08 to 2026-06-09

- Full Variable Product (Variations) sync support.
- Item Specifics as WooCommerce Attributes.
- Rate limit auto-retry for large imports.
- UI/UX overhaul with modern tab navigation.

---

## v1.1.0 - v1.1.6 - 2026-05-11 to 2026-06-08

- Smart duplicate SKU resolution.
- Global Marketplace Support (UK, CA, AU, DE, etc.).
- Preserve Categories option.
- WooCommerce HPOS and 10.0 compatibility.

---

## v1.0.0 - v1.0.3 - 2026-04-09 to 2026-04-29

- Initial release with eBay OAuth 2.0 import.
- Push to eBay exporter module (v1.0.2).
- Per-order sale sync dashboard panel (v1.0.3).
