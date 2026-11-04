# eBay Price

From 3.29.0 you can sell at a different price on eBay than on your website. Your website keeps its own price. With no eBay price and no rule, every push sends exactly what it sent before: the regular price.

---

## A Product's Own eBay Price

- **Simple products**: the **eBay Price** section of the product's **eBay Listing** tab has an eBay price field. It shows what will be sent, as "Sent to eBay: ...".
- **Variable products**: each variation has its own eBay price, in its own prices under **Variations**.

Whatever you type there is what eBay gets. Leave it empty and the product goes to eBay at its regular price, or under the eBay price rule if you set one.

To set eBay prices in bulk, use WooCommerce's own product CSV import and export: the column is **Meta: _ebay_export_price**.

---

## The eBay Price Rule

**Settings -> Push to eBay Settings -> eBay Price** sets a price for every product without an eBay price of its own:

- **The regular price (no rule)** - the default
- **The regular price plus a percentage**
- **The regular price plus a fixed amount**
- **The regular price plus a percentage and a fixed amount**

with **Percentage (%)**, **Fixed amount** and **Rounding**: **None**, **Up to .99** or **Up to a whole number**.

The percentage comes first, then the amount, then the rounding. Both figures are a markup, zero or more, and can be typed as "10%", "$1" or "1,50". Settings does not save a minus figure, or one it cannot read, and says why. Rounding never lowers the price.

The rule and a product's eBay price are used everywhere a push sends a price: new listings, Updates, Verify, an auction's opening bid, each variation's price, and Best Offer thresholds given as a fraction of the price. An Update never changes a running auction's opening bid, because eBay refuses a new opening bid once there are bids. Relist keeps the price the listing had on eBay.

---

## eBay Prices Include Tax

**eBay Prices Include Tax** (**No**, **Auto** or **Yes**) is for shops whose WooCommerce calculates tax on prices entered without it.

- On **eBay UK, Germany, France, Italy, Spain and Australia**, whose buyers see prices with tax in them, Yes or Auto adds your WooCommerce tax rate (for each product's tax class, at your shop's address) before the eBay price rule. An import takes it off again.
- On **eBay US and Canada** nothing is added, whichever you choose: eBay adds sales tax at checkout there.
- Nothing is added when your prices are entered with tax, or to a product's own eBay price.

It is **No** unless you change it.

---

## The 0.99 Minimum

A push never sends eBay less than 0.99 from the rule, tax or a product's own eBay price. It stops instead, and the product's eBay tab and the log say why.

---

## Imports and Overwrite Price

With **Overwrite Price** on, an import never writes a marked-up eBay price into your website price:

- A product with its own eBay price has eBay's price changes put into its eBay price field. Its website price is left alone.
- Under the rule, the website price changes only when the price on eBay has changed since TCGiant Sync last sent or read it, and then to the website price the rule turns into eBay's.

Until a listing's eBay price has been sent or read once, it is not taken as a change. So switching the rule on never takes the markup off your website prices. It also means a price you change on eBay in that time (up to a week after you switch the rule on, until the weekly full sync has read every listing) is kept off your website price, and the next push sends the rule's price over it. Change prices on your website, or push first.

---

## Where You See the Price

The **Listings** screen's **Price** column and the product's eBay tab show the price that goes to eBay, and say how it was worked out when it is not simply the regular price. For an auction, the price shown is the opening bid a new listing would get.

---

## Next Steps

- **[Push to eBay](Push-to-eBay)** - Push products at their eBay price
- **[Settings and Data Mapping](Settings-and-Data-Mapping#push-to-ebay-settings)** - The rest of the push settings
