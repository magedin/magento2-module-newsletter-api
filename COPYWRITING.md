# MagedIn Newsletter API for Magento 2

Sales text for the product page. It is based on the current code, which is not released yet: its code, documentation and tests. Prices, support terms and license terms are not here: they are defined on the website.

## Name and promise

- Name on the sales page: **MagedIn Newsletter API for Magento 2**
- SKU: `MGD-M2XF-MKT-NEWSLETTERAPI` (suggested)
- Module name: `MagedIn_NewsletterApi`
- Composer package: `magedin/module-newsletter-api`
- Promise: **Newsletter subscriptions of Magento in your app, headless store or integration.**

## The problem and who has it

Magento has a newsletter, but its REST API has no simple way to subscribe a visitor, to unsubscribe or to read the status. Each project ends up writing its own code.

- Headless stores and mobile apps.
- Integrations with CRM and email tools.

## Features and benefits

**Three ways to use it**
- Customers manage their own subscription with their token.
- Guests subscribe and unsubscribe by email.
- Integrations manage the subscription of any customer, with a permission.

**Protection for the open addresses**
- Limit of requests per hour for each IP address.
- reCAPTCHA.
- Unsubscription confirmed by email.
- The same answer for every email address, so nobody finds out who is subscribed.

**Follows Magento**
- Respects the newsletter settings of each store view, such as Need to Confirm.

## How it works

1. Install the extension and choose the protections that you want.
2. Your app calls the addresses in `/rest/V1/newsletter/`.
3. The subscribers appear in Magento's own list.

## Settings and defaults

Stores > Configuration > Customers > Newsletter > Newsletter API: Guest Protection.

| Setting | Default | What it does |
| --- | --- | --- |
| Confirm Unsubscription by Email | No | The guest is unsubscribed only after opening a link sent by email |
| Confirmation Email Template | The built-in one | The email above |
| Requests per Hour for Each IP Address | 0 | Limit of requests. 0 means no limit |
| Require reCAPTCHA | No | The request needs a valid reCAPTCHA token |
| Same Answer for Every Email Address | No | Does not reveal who is subscribed or has an account |

## What people see

**Customer:** Nothing new in the pages of the store. They receive Magento's newsletter emails and, if you turn it on, the email that confirms the unsubscription.

**Admin:** The settings above. The subscribers are in Magento's own list.

## Luma and Hyvä

Works with any theme. The extension is an API.

## Requirements and tested versions

- Magento 2.4.0 or newer and PHP 7.4 or newer.
- For reCAPTCHA, the keys configured in Magento for the newsletter.

Tested: Magento Open Source 2.4.9 and 2.4.8-p5 with PHP 8.4, and 2.4.7-p10 with PHP 8.3.

Also tested on Adobe Commerce 2.4.9, and on Adobe Commerce 2.4.9 with B2B 1.5.3, in production mode: subscriptions of customers and guests, and the limit of requests.

Not tested: the latest fixes on 2.4.8 and 2.4.7, production mode on 2.4.8 and 2.4.7, PHP 7.4, a valid reCAPTCHA token, SOAP in a live store.

## Installation and update

```
composer require magedin/module-newsletter-api
bin/magento module:enable MagedIn_NewsletterApi
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:clean
```

In production mode, also run `bin/magento setup:static-content:deploy` before cleaning the cache.

Nothing else to know before an update.

## Limits

- It has no GraphQL.
- It does not send newsletters. It manages who receives them.
- The protections are off after the installation. Turn on the ones that you need.
- A refused operation also answers with HTTP status 200, so the app must read `success`.

## Questions and answers

**Can a guest subscribe the email of a customer account?** No. The customer uses the address with the token.

**Which permission does an integration need?** Marketing > Communications > Newsletter Subscribers.

## SEO

- Title: Newsletter REST API for Magento 2 | MagedIn
- Description: REST API to subscribe, unsubscribe and read the newsletter status in Magento 2, for customers, guests and integrations.
- Short description: Subscribe and unsubscribe customers and guests by REST API, with limits, reCAPTCHA and confirmation by email.

## What changed in the next version

- Fixed: the newsletter settings of each store view are respected.
- Fixed: subscriptions no longer go to a store view that sends no newsletter.
- Fixed: simultaneous requests no longer create duplicate subscribers.
