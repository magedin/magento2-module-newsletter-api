# Changelog

## Unreleased

### Fixed

- Subscriptions sent with `store_id` 0, or through `/rest/all`, were saved in the admin store, where no newsletter is
  sent. They now go to the default store view.
- An unknown `store_id` was replaced by the default store view without any notice. It is now refused.
- The settings *Enabled* and *Allow Guest Subscription* are read from the store view of the request. *Enabled* used to
  be ignored, and *Allow Guest Subscription* ignored the `store_id`.
- Guests can unsubscribe when *Allow Guest Subscription* is off.
- A customer who unsubscribes before confirming the subscription is really unsubscribed.
- The status of a customer also considers a subscription made as a guest with the same email.
- Email addresses follow the same rules as the storefront. Domains that Magento accepts are no longer refused.
- Internal errors go to the log, and the response has a generic message.
- Unsubscribing a customer without a subscription returned an empty message.
- With accounts shared per website, a customer is subscribed and unsubscribed only in the website of the account. The
  store view of another website is refused.
- Simultaneous requests for the same person no longer create duplicate subscriptions.
- Disabled store views accept no new subscriptions.

### Changed

- Magento 2.4.0 or later is required. The extension never worked in 2.3, which does not have the classes it uses.
- The constructor of `Model\NewsletterManagement` depends on `SubscriptionManagerInterface`, on Magento's email
  validator, on a logger and on the new `Model\Config` and `Service` classes. Its validation methods are now private.

### Added

- Optional protection for the endpoints without a token, off by default: confirmation of the unsubscription by email, a
  limit of requests per hour for each IP address, reCAPTCHA, and the same answer for every email address.
- Unit tests and the Brazilian Portuguese translation.

## 1.0.1

- Fixed the error when a guest unsubscribed an email that was not subscribed.
- Compatibility with PHP 8.4.

## 1.0.0

- First version.
