# Troubleshooting and Logs

TCGiant Sync records what it does and why. Most problems are explained in the activity log, in plain words.

---

## The Activity Log

Every import, push, stock change and eBay error is recorded with a timestamp and a severity.

| Location | What You See |
|---|---|
| **Dashboard -> Recent Activity** | The most recent events |
| **TCGiant Sync -> Logs** | The **Full Activity Log**, with **Clear All Logs** |
| The product's **eBay Listing** tab -> **Import Sync Log** | That product's own history |

Times are shown in your own timezone. **Log Detail** in **Settings -> Import Settings -> Scheduling** chooses **Everything** (the default), **Warnings and errors only** or **Errors only**. The log file is kept to a limited size: older entries make way for new ones.

---

## The Dashboard

**TCGiant Sync -> Dashboard** shows:

- **Sync Health**: **Healthy**, **Action Needed** or **Not Connected to eBay**, with the sync's progress.
- **System Health**: the **eBay Connection**, your **License**, whether **Export Policies** are configured, and whether **Website stock to eBay** is On or Off. It also warns when your site's PHP version may be affected by PHP2Shell, a security flaw in PHP itself (PHP 8.2.35, 8.3.36, 8.4.27 and 8.5.12 have the fix; ask your host).
- **Total Imported** and **Total Exported**, **Quick Actions**, and **Recent Sales — Sync to eBay**.

While the sync works through a backlog, a notice on the plugin's screens says so in yellow, with how far it has got. It turns red, with the reason, when the sync stops moving.

---

## Common Issues

### My site is treated as a staging copy

A copy of your shop carries your eBay connection with it, so TCGiant Sync decides on every site whether it is the live shop. A site it treats as a copy sends nothing to eBay (no stock changes, no new, revised, ended or relisted listings, no photo uploads, no tracking numbers), but still reads from eBay. A notice on the TCGiant Sync screens says when a site is treated as a copy, and why.

A site is treated as a copy when, for example, WordPress's environment type is local, development or staging, or its address is localhost, ends in .local or .test, or starts with staging., dev. or test. in front of your own domain. The full list of rules is in the plugin's FAQ.

If your live shop's address looks like a copy (a live shop at dev.yourshop.com, say), an administrator can press **This is my live shop** in the notice on the Dashboard. It applies to that exact address only. It cannot overrule `WP_ENVIRONMENT_TYPE`: change that in wp-config.php or your host's settings.

You can also decide in wp-config.php, above the "That's all, stop editing!" line:

- `define( 'TCGIANT_SYNC_IS_STAGING', false );` treats the site as your live shop. Only set this on the live shop itself.
- `define( 'TCGIANT_SYNC_IS_STAGING', true );` keeps a site off eBay, whatever its address. Set this on a copy at an address no rule matches, such as a host's temporary address.

### A push was refused before it reached eBay

The message on the product's eBay tab says why and what to do. The usual ones:

| Message about | What to do |
|---|---|
| A trading card outside eBay's three single-card categories | Choose CCG Individual Cards, Non-Sport Trading Card Singles or Sports Trading Card Singles with **Browse eBay Categories**, or set the Item Type to **All Other** |
| A coin parent category | Choose a subcategory with **Browse eBay Categories** |
| A business policy for motor vehicles only | Choose another policy, or press **Fetch / Refresh Policies from eBay** if you changed it on eBay |
| A price under 0.99 | Check the product's eBay price and the eBay price rule ([eBay Price](eBay-Price)) |
| A missing item specific | Fill it in under **Item Specifics** on the eBay tab |
| A description over 500,000 characters | Shorten the description or the template |

See [Push to eBay](Push-to-eBay#checked-before-anything-reaches-ebay) for the full list.

### Products failing to push, refused by eBay

The activity log shows eBay's own error.

| Error | Fix |
|---|---|
| Missing item specifics | Open **Item Specifics** on the eBay tab: it shows what the category requires and what is missing. |
| Missing Business Policies | **Settings -> Push to eBay Settings -> Fetch / Refresh Policies from eBay**, then choose all three. |
| Not authorised | Reconnect to eBay in **Settings**. |
| "A mixture of Self Hosted and EPS pictures are not allowed" | Fixed in 3.27.8: when any of a listing's photos is already on eBay, all its photos now go on eBay. Update the plugin. |

### A push your server stopped part way

If your host stopped a push after eBay made the listing, the product's eBay tab says the push did not finish. For listings pushed from 3.28.7 on, the next sync finds the listing and links it to the product, so no copy is made. Otherwise use **Link to this listing** with the item number, rather than pushing again.

### A full sync stopped part way

1. If it says **Scanning** or **Importing** with nothing moving, wait about five minutes: a full sync your host stopped carries on by itself.
2. Use **Resume Import** on the **Import from eBay** screen or the Dashboard. It carries on from where the sync stopped.
3. **Process Queue** runs pending background jobs now, if WordPress cron is slow on your site.
4. **Emergency Stop** cancels all pending and scheduled sync jobs.

### eBay's call limit

eBay limits how many calls an account can make. When eBay says its limit has been reached, the sync waits and tries again, and keeps its progress. No action is needed.

Every TCGiant shop also shares one daily allowance of eBay calls. Past 80% of it, hand edits and imports wait until just after midnight UTC; sales and changes to 0 still go.

### Automatic sync isn't running

1. Check the **Auto-Sync Interval** in **Settings -> Import Settings -> Scheduling** is not **Disabled (Manual Only)**. Scheduling works on the free tier too.
2. **WordPress cron needs site traffic.** On a site with very few visitors, scheduled jobs may be late.

**Fix for low-traffic sites:** ask your host to run WordPress cron from the server, for example:

```
*/5 * * * * wget -q -O - https://yoursite.com/wp-cron.php?doing_wp_cron > /dev/null 2>&1
```

### Duplicate products

- Products imported by another plugin, or made by hand, are not linked to an eBay listing, so the import can't know they already exist. Use **Link to this listing** on the product's eBay tab, with the item number.
- Before 3.28.0, relisting on eBay could create a second product. **Look for products that may be the same item twice** on [Stock Review](Listings-and-Stock-Review#stock-review) lists such pairs.

### An item sold on eBay is still for sale on my website

- Check **Stock Review** for products that sold out on eBay and are still here.
- Check that the product is linked to its listing (its eBay tab shows the item number).
- Each eBay sale of a linked product gets a stock check within minutes. If it could not reach eBay, it tries again over several hours, and Stock Review lists it if it gives up.

### Weight/dimensions not importing

- Set **Overwrite Weight & Dimensions** to Yes in **Settings -> Data Mapping (Re-imports)**.
- They come from the eBay listing's package details. If the listing has none, there is nothing to import.

---

## Tips

1. **Check the log first.** It usually names the product, the listing and the reason.
2. **Start with a small category.** On a large store, import one small category first to check the mapping.
3. **Set Data Mapping before your first import.** Decide which side wins for each field before thousands of products are imported.
4. **Use Preserve Categories** for products you want to keep on your website after their eBay listing ends.
5. **Back up your database** before a large import.

---

## Getting Support

1. Go to **TCGiant Sync -> Logs**.
2. Copy the recent error messages.
3. Email **hello@tcgiant.com** with:
   - your site URL,
   - the error messages from the log,
   - what you were trying to do when it happened.
