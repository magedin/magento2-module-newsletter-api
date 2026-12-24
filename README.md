# Newsletter API for Magento 2 by MagedIn Technology

REST endpoints to subscribe, unsubscribe and read the newsletter status of customers and guests.

## Features

- Customers manage their own subscription with their token.
- Guests subscribe and unsubscribe by email.
- Integrations manage the subscription of any customer with an admin or integration token.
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

In production mode, also run `bin/magento setup:di:compile`.

### Manual installation

Copy the files to `app/code/MagedIn/NewsletterApi` and run the two `bin/magento` commands above.

## Configuration

The extension has no settings of its own. It follows **Stores > Configuration > Customers > Newsletter**:

| Setting | Effect on the API |
| --- | --- |
| Enabled | When it is off, nobody can subscribe. Unsubscribing still works. |
| Allow Guest Subscription | When it is off, guests cannot subscribe. They can still unsubscribe. |
| Need to Confirm | When it is on, the subscription waits until the person opens the link sent by email. |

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

These two endpoints are public. Limit the number of requests to them in your web server or firewall. An email that
belongs to a customer account is refused, and the customer must use the endpoints with a token.

### Store view

`store_id` is optional in every operation. Without it, the store view comes from the address: `/rest/<store code>/V1/...`
uses that store view, and `/rest/V1/...` uses the default one. The ID 0 and `/rest/all` also mean the default store view.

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

A refused operation also answers with HTTP status 200, so check `success`.

## Technical implementation

`Api\NewsletterManagementInterface` is the service behind all the endpoints. It checks the request and uses Magento's
`SubscriptionManagerInterface`, so the usual emails and events of the newsletter still happen.

## Customization

Write plugins for `MagedIn\NewsletterApi\Api\NewsletterManagementInterface`.

## Troubleshooting

- **`The consumer isn't authorized`**: the token is missing, expired or without the permission above.
- **`This account cannot be subscribed or unsubscribed at this moment`**: the email belongs to a customer account. Use
  the endpoints with a token.
- **`Something went wrong with the subscription`**: the details are in `var/log/system.log`.

## Support

Email: support@magedin.com

## Changelog

See the [CHANGELOG.md](https://github.com/magedin/magento2-module-newsletter-api/blob/master/CHANGELOG.md) file.
