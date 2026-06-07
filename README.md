# Nijipe Documentation

**Documentation for Nijipe | non-custodial Bitcoin and Lightning payment infrastructure.**

Nijipe provides financial rails for the internet economy. This repository contains the public documentation for Nijipe's APIs, SDKs, and integrations.

## Table of Contents

- [Getting Started](./getting-started)
- [Authentication](#authentication)
- [Invoices](./invoices)
- [Hosted Checkout](./hosted-checkout)
- [Webhooks](./webhooks)
- [Lightning Payments](./lightning)
- [XPUB/ZPUB Address Derivation](./xpub-address-derivation)
- [Sandbox Testing](./sandbox)
- [API Reference](./api-reference)

## Getting Started

To start accepting Bitcoin and Lightning payments with Nijipe, you'll need an API key. Sign up at [nijipe.com](https://nijipe.com) to get your keys.

Nijipe is non-custodial: you connect your own infrastructure (via XPUBs or direct node connections), and we handle the checkout, monitoring, and webhooks.

## Authentication

All API requests require an API key. Pass it in the `Authorization` header as a Bearer token:

```http
Authorization: Bearer njp_test_...
```

## Support

If you need help, please reach out via [support@nijipe.com](mailto:support@nijipe.com) or open an issue in this repository.

## License

MIT License. See [LICENSE](LICENSE) for details.
