# Welcome to the TCGiant Sync Wiki

**TCGiant Sync** is a bidirectional eBay <-> WooCommerce sync plugin built for multi-channel e-commerce sellers. Import your entire eBay inventory into WooCommerce, push WooCommerce products back to eBay as live listings, and keep stock perfectly synced across both platforms -- all from one dashboard.

Whether you sell trading cards, collectibles, coins, toys, or anything else on eBay, TCGiant Sync keeps both storefronts in lockstep so you never oversell.

---

## Quick Start (5 Minutes)

1. **Install the plugin** -> [Installation and Setup](Installation-and-Setup)
2. **Connect your eBay account** -> Click "Connect to eBay" in Settings
3. **Import your listings** -> [Import from eBay](Import-from-eBay)
4. **Optional: Push products to eBay** -> [Push to eBay](Push-to-eBay)

That's it -- stock syncs automatically from there.

---

## Documentation

### Getting Started
- **[Installation and Setup](Installation-and-Setup)**
  *Requirements, installing the plugin, connecting to eBay, and configuring your first import.*

### Core Workflows
- **[Import from eBay](Import-from-eBay)**
  *Pulling eBay listings into WooCommerce -- manual imports, scheduled automation, data mapping, large inventory tips, and what to expect with 5,000+ items.*
- **[Push to eBay](Push-to-eBay)**
  *The unified eBay Listing tab, step-by-step push wizard (Item Type > Category > Condition > Push), category auto-suggestion, readiness checklist, bulk push, and smart revision detection.*

### Reference
- **[Settings and Data Mapping](Settings-and-Data-Mapping)**
  *Complete guide to every setting -- sync schedules, overwrite rules, category mapping, preserve categories, Item Specifics as tags, weight/dimensions, and more.*
- **[Changelog](Changelog)**
  *Version history and release notes.*

### Support
- **[Troubleshooting and Logs](Troubleshooting-and-Logs)**
  *Reading the Activity Log, diagnosing common errors, rate limit recovery, and contacting support.*

---

## What's New in v1.7.0

### Unified "eBay Listing" Tab
The old "Grading & Condition" and "TCGiant Sync" product tabs have been merged into a **single "eBay Listing" tab** with a guided 4-step flow:

```
1. Item Type        ->  Trading Cards or Coins (visual card selector)
2. eBay Category    ->  Auto-suggest, browse, or pick from dropdown
3. Condition        ->  Graded (with grader + grade) or Ungraded
4. Push to eBay     ->  Readiness checklist + push button
```

### Category Auto-Suggestion
Click **"Suggest Category from Title"** and eBay's Taxonomy API returns the best-match leaf categories as clickable pills. No more guessing category IDs.

### Pre-Push Readiness Checklist
Before pushing, a built-in checklist validates:
- Category is set and matches item type
- Condition is fully configured (grader + grade for graded items)
- Business Policies are configured
- Product has at least one image
- Title is within eBay's 80-character limit

### Performance Improvements
- Smart AJAX polling with adaptive intervals
- Transient caching for sync stats and static category lists
- Pre-push validation runs synchronously before queuing

---

## Free vs Pro

| | Free | Pro |
|---|---|---|
| Import from eBay | Up to 50 products | Unlimited |
| Push to eBay | Unlimited | Unlimited |
| Automated sync schedule | Manual only | 15min / Hourly / Daily |
| Stock sync | Yes | Yes |
| Priority support | No | Yes |

Upgrade to Pro at [tcgiant.com/pro](https://tcgiant.com/pro).
