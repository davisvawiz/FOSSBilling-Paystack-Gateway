# FOSSBilling Paystack Gateway

A Paystack payment gateway integration for [FOSSBilling](https://fossbilling.org/).

**Developer:** [Davis Vawiz](https://davisvawiz.space)  
**Version:** 1.2.0  
**License:** Apache-2.0

[**View Demo**](https://demo.davisvawiz.space) · [**Donate to support development**](https://davisvawiz.space/donate) · [**Source code on GitHub**](https://github.com/davisvawiz/fossbilling-paystack)

**Demo notice:** The demo is frontend-only and is provided to preview the interface and see how the integration is presented. It is not a live FOSSBilling installation and does not process real Paystack payments.

This is an independent community integration. It is not an official product of FOSSBilling or Paystack.

## Demo and donations

Visit the [frontend demo](https://demo.davisvawiz.space) to preview the interface and see how the integration works from the customer's perspective. The demo is frontend-only: it is not connected to a live FOSSBilling backend and must not be used to make real payments.

If this project is useful to you, you can [donate to support ongoing development](https://davisvawiz.space/donate). Donations are optional and do not affect the rights granted by the Apache-2.0 license.

## Features

- Paystack InlineJS checkout.
- Separate test and live API credentials.
- Server-side transaction verification.
- Invoice amount and currency validation.
- Duplicate transaction protection.
- FOSSBilling-native transaction processing.
- Customer return and invoice status handling.

## Requirements

- FOSSBilling 0.8.9 (verify compatibility with your installed release).
- PHP 8.0 or newer.
- PHP cURL extension.
- An active Paystack merchant account and valid API credentials.

## Installation

1. Back up your FOSSBilling installation.
2. Copy `Paystack.php` into your FOSSBilling payment adapter directory:
   `src/library/Payment/Adapter/`
3. Copy `paystack.png` into:
   `html/assets/img/gateways/`
4. Clear the FOSSBilling cache if required by your installation.
5. Sign in to the FOSSBilling administrator panel and open **System Settings → Payment Gateways**.
6. Enable **Paystack** and configure your API credentials.
7. Start with test credentials and complete a full test invoice payment before switching to live mode.

The adapter references the logo as `paystack.png` in lowercase. Keep the filename lowercase on case-sensitive servers.

## Configuration

Configure the following credentials in the FOSSBilling administrator panel:

| Setting | Description |
| --- | --- |
| Live Public Key | Paystack live public key |
| Live Secret Key | Paystack live secret key |
| Test Public Key | Paystack test public key |
| Test Secret Key | Paystack test secret key |

Never expose your Paystack secret key in frontend JavaScript, screenshots, issue reports, or public repositories.

## Payment verification

The browser checkout result is not treated as proof of payment. The adapter verifies the transaction with Paystack's server-side API and validates the transaction details before processing the invoice through FOSSBilling.

Use HTTPS and keep FOSSBilling, PHP, and this gateway updated. Test successful, failed, duplicate, and interrupted payment flows in a staging environment before production use.

## Troubleshooting

**Paystack checkout does not open**
- Confirm that the public key is configured correctly.
- Check browser developer tools for JavaScript errors.
- Confirm that the customer's browser can load Paystack's checkout script.

**Payment succeeds but the invoice remains unpaid**
- Check FOSSBilling transaction records and application logs.
- Confirm that the secret key is correct.
- Check the server's outbound HTTPS connectivity to the Paystack API.
- Confirm that the transaction amount and currency match the invoice.

**Customer is not returned to the invoice**
- Check the invoice return URL and FOSSBilling application logs.
- Check for browser or network errors during the return step.

For defects or feature requests, open an issue in the GitHub repository.

## Contributing

Bug reports, compatibility testing, documentation improvements, and pull requests are welcome. Please include your FOSSBilling version, PHP version, and sanitized error details when reporting a problem. Never include API secrets or customer payment information.

## Developer and support

- Developer: [Davis Vawiz](https://davisvawiz.space)
- GitHub: https://github.com/davisvawiz
- Demo: https://demo.davisvawiz.space (frontend-only preview)
- Donations: https://davisvawiz.space/donate

Donations are voluntary and are not required to use, modify, or redistribute this software under its license.

## License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE).
