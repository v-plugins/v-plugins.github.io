---
title: Privacy Policy
---

# Privacy Policy: Subscribe & Save Helper for Amazon

Last updated: 2 December 2026

Subscribe & Save Helper for Amazon (“the extension”) is not affiliated with, endorsed by, or sponsored by Amazon.

## What the extension stores

To show your savings and subscription count, the extension keeps the following on your own device:

- your settings (the toggles in the popup),
- each Subscribe & Save discount it applied: date, Amazon site, product title, ASIN, order number, discount percentage, amount saved and currency,
- products an order subscribed you to: date, Amazon site, product title, ASIN and order number,
- the number of active subscriptions last seen on Amazon’s subscriptions page.

This data is kept in Chrome’s local extension storage. It stays on your computer, is not synced to other devices, and is never sent to the developer or anyone else. At most the 500 most recent discounts and 200 subscribed products are kept. Uninstalling the extension deletes all of it.

## Temporary data in your Amazon tab

While you use Amazon, the extension also keeps a few short-lived notes in that Amazon tab’s own session storage. Closing the tab deletes them:

- in your basket, the request headers Amazon’s basket page adds to its own Subscribe & Save requests, including Amazon’s security token. The extension uses them for at most six hours, only to send the same kind of request back to Amazon when “Fast opt-in” is enabled,
- in your basket, the items it is switching Subscribe & Save on for (item id, product title, ASIN, price and discount), for at most one minute, so it can confirm them after the page reloads,
- at checkout, a marker that “Fast opt-in” was already tried on that page, so it is not tried twice.

## What the extension sends

The extension has no server. It contains no analytics, tracking, advertising or remote code, and it never sends data to the developer or to any third party.

It only runs on Amazon pages you have open on amazon.de, amazon.com and amazon.co.uk, and it only sends requests to Amazon, from your open Amazon page and with your existing Amazon session:

- **In your basket**, when auto-apply is enabled, it switches Subscribe & Save on for items that offer a discount. With “Fast opt-in” enabled, it does this by sending Amazon the same request Amazon’s basket page sends when you flip the switch yourself, one per item, and may then load your basket again to show the result.
- **At checkout**, when auto-apply is enabled, it ticks the Subscribe & Save boxes that give a discount on that order and unticks those whose discount only applies to later deliveries. With “Fast opt-in” enabled, it sends Amazon the same opt-in request the checkout page itself uses, then reloads the page.
- **On your subscriptions page**, when you click its Cancel or Cancel all button, it asks Amazon for that subscription’s cancellation form and sends Amazon’s own cancellation request. If that is not possible, it goes through Amazon’s own cancellation dialogs instead.

These requests go only to Amazon and are covered by Amazon’s own privacy notice.

## Permissions

- **Storage**: to keep the data described above on your device.
- **Access to amazon.de, amazon.com and amazon.co.uk**: to read basket, checkout, order confirmation and subscriptions pages, and to apply discounts and cancellations there. The extension does not run on any other website.

## Sharing and sale of data

The developer receives no user data, so none is collected, sold or shared. Use of information from Amazon pages complies with the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Changes

Changes to this policy will be posted on this page with a new “Last updated” date.

## Contact

For questions about this policy, use the developer contact email shown on the extension’s Chrome Web Store page.
