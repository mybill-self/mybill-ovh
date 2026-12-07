# OVHcloud for MyBill

OVHcloud domains through the OVH API. Register, transfer, renew, nameservers, transfer lock, auth code and WHOIS privacy. Orders are paid from your OVH account’s default payment method.

This is the official OVHcloud domain registrar for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- OVHcloud website: https://www.ovhcloud.com/en/domains/

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **OVHcloud** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the OVHcloud credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Application Key | text | Yes |
| Application Secret | password | Yes |
| Consumer Key | password | Yes |
| API Region | text | No |
| OVH Subsidiary | text | No |

- **Application Key** — Create an app at eu.api.ovh.com/createApp (or the ca/us site).
- **Consumer Key** — Give it GET, POST, PUT and DELETE on /domain/*, /me/* and /order/*.
- **API Region** — eu, ca or us. Leave empty for eu.
- **OVH Subsidiary** — Your account country for orders, for example FR, GB, DE, CA or US. Leave empty to match the region.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-ovh/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
