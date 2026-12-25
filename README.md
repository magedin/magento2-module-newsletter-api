# Newsletter API for Magento 2 by MagedIn Technology

REST endpoints to subscribe, unsubscribe and read the newsletter status of customers and guests.

## Features

- Customers manage their own subscription with their token.
- Guests subscribe and unsubscribe by email.
- Integrations manage the subscription of any customer with an admin or integration token.
- Optional protection of the endpoints without a token: email confirmation, request limit, reCAPTCHA and neutral answers.
- Every store view is supported, and the newsletter settings of Magento are respected.
- Messages in English and Brazilian Portuguese.

## Requirements

- Magento 2.4.0 or later
- PHP 7.4 or later

## Installation

```bash
composer require magedin/module-newsletter-api
bin/magento module:enable MagedIn_NewsletterApi
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

### Manual installation

Copy the files to `app/code/MagedIn/NewsletterApi` and run the two `bin/magento` commands above.

## Configuration

All the settings are in **Stores > Configuration > Customers > Newsletter**. The extension follows these settings of
Magento:

| Setting | Effect on the API |
| --- | --- |
| Enabled | When it is off, nobody can subscribe. Unsubscribing still works. |
| Allow Guest Subscription | When it is off, guests cannot subscribe. They can still unsubscribe. |
| Need to Confirm | When it is on, the subscription waits until the person opens the link sent by email. |

### Guest protection

The group **Newsletter API: Guest Protection** applies to the two endpoints that work without a token. Everything is off
by default, and each setting can have its own value in each website.

| Setting | Effect |
| --- | --- |
| Confirm Unsubscription by Email | The guest receives an email with a link, and is unsubscribed only after opening it. |
| Confirmation Email Template | The email above. Create your own version in **Marketing > Email Templates**. |
| Requests per Hour for Each IP Address | More requests than this receive HTTP status 429. Use 0 for no limit. |
| Require reCAPTCHA | The request needs a valid token in the `X-ReCaptcha` header. |
| Same Answer for Every Email Address | The answer does not reveal who is subscribed or has an account. |

Before you turn on the limit or reCAPTCHA:

- Behind a proxy or CDN, the web server must pass the IP address of the visitor to Magento. Otherwise, all visitors share
  the same limit.
- reCAPTCHA works only when **Security > Google reCAPTCHA Storefront > Enable for Newsletter Subscription** is set, with
  its keys. Without that, requests are accepted without a token.
- With reCAPTCHA, send the request to an address of the website of the subscription. `/rest/all`, SOAP and a `store_id`
  of another website are refused.
- Asynchronous and bulk requests (`/rest/async`) carry no IP address or token, so the limit and reCAPTCHA refuse them
  when they run.

### Permissions

Admin and integration tokens need the permission **Marketing > Communications > Newsletter Subscribers**.

## Usage

All addresses start with `/rest`, such as `https://example.com/rest/V1/newsletter/subscription/mine`.

### With a customer token

| Operation | Endpoint |
| --- | --- |
| Read the subscription | `GET /V1/newsletter/subscription/mine` |
| Subscribe | `POST /V1/newsletter/subscription/mine` |
| Unsubscribe | `DELETE /V1/newsletter/subscription/mine` |

### With an admin or integration token

| Operation | Endpoint | Body |
| --- | --- | --- |
| Read the subscription | `GET /V1/newsletter/subscription/:customerId` | |
| Subscribe | `POST /V1/newsletter/subscription` | `{"customer_id": 1, "store_id": 1}` |
| Unsubscribe | `POST /V1/newsletter/subscription/delete` | `{"customer_id": 1, "store_id": 1}` |

### Without a token

| Operation | Endpoint | Body |
| --- | --- | --- |
| Subscribe | `POST /V1/newsletter/guest-subscription` | `{"email": "jane@example.com", "store_id": 1}` |
| Unsubscribe | `POST /V1/newsletter/guest-subscription/delete` | `{"email": "jane@example.com", "store_id": 1}` |

These two endpoints are public. See [Guest protection](#guest-protection) to limit and confirm their requests.

An email that belongs to a customer account is refused, and the customer must use the endpoints with a token.

### Store view

`store_id` is optional in every operation. Without it, the store view comes from the address: `/rest/<store code>/V1/...`
uses that store view, and `/rest/V1/...` uses the default one. The ID 0 and `/rest/all` also mean the default store view.

When the customer accounts are shared per website, the store view must belong to the website of the customer. Integrations
of a store with more than one website must inform the `store_id` or the store view in the address.

### Responses

Reading returns:

```json
{"subscriber_id": 7, "email": "jane@example.com", "status": 1, "status_description": "subscribed"}
```

| `status` | `status_description` | Meaning |
| --- | --- | --- |
| 1 | `subscribed` | Receives the newsletter |
| 2 | `not_active` | Waits for the confirmation by email |
| 3 | `unsubscribed` | Unsubscribed, or never subscribed (`subscriber_id` is 0) |
| 4 | `unconfirmed` | Waits for the confirmation of the customer account |

Subscribing and unsubscribing return:

```json
{"success": true, "message": "Thank you for your subscription."}
```

A refused operation also answers with HTTP status 200, so check `success`. The guest protection has two exceptions: status
429 when the limit is reached, and status 400 when the reCAPTCHA token is missing or wrong.

## Technical implementation

`Api\NewsletterManagementInterface` is the service behind all the endpoints. It checks the request and uses Magento's
`SubscriptionManagerInterface`, so the usual emails and events of the newsletter still happen.

`Service\SubscriptionLock` runs one subscription at a time for each person, so simultaneous requests do not create
duplicates.

The guest protection is in `Service\GuestRequestValidator` (limit and reCAPTCHA rules), `Service\RequestCounter` (counts
kept in the Magento cache, with the IP address hashed) and `Service\UnsubscribeConfirmationSender`. The reCAPTCHA check
itself is done by Magento. Cleaning the cache restarts the counts.

## Customization

Write plugins for `MagedIn\NewsletterApi\Api\NewsletterManagementInterface`.

## Troubleshooting

- **`The consumer isn't authorized`**: the token is missing, expired or without the permission above.
- **`This account cannot be subscribed or unsubscribed at this moment`**: the email belongs to a customer account. Use
  the endpoints with a token.
- **`This account belongs to another website`**: inform a store view of the website of the customer.
- **HTTP status 429**: the IP address reached the limit of requests per hour. If everyone gets it, the web server is not
  passing the IP address of the visitor.
- **`ReCaptcha validation failed, please try again`**: the `X-ReCaptcha` header is missing, or its token expired.
- **`Something went wrong with the subscription`**: the details are in `var/log/system.log`.

## Support

Email: support@magedin.com

## Changelog

See the [CHANGELOG.md](https://github.com/magedin/magento2-module-newsletter-api/blob/master/CHANGELOG.md) file.
