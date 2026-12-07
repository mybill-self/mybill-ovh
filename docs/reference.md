# OVHcloud integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: domain registrar
- Slug: `ovh`
- Class: `Modules\DomainProviders\Ovh\OvhRegistrar`
- Installed path: `modules/domain_providers/ovh/OvhRegistrar.php`

## Capabilities reported to MyBill

- `availability` — check domain availability
- `register` — register domains
- `transfer` — transfer domains
- `renew` — renew domains
- `sync` — sync expiry and status
- `nameservers` — read and save nameservers
- `lock` — set the registrar lock
- `epp` — retrieve EPP codes
- `privacy` — toggle WHOIS privacy

## Settings

- `app_key` (text), required — Application Key. Create an app at eu.api.ovh.com/createApp (or the ca/us site).
- `app_secret` (password), required — Application Secret
- `consumer_key` (password), required — Consumer Key. Give it GET, POST, PUT and DELETE on /domain/*, /me/* and /order/*.
- `region` (text) — API Region. eu, ca or us. Leave empty for eu.
- `subsidiary` (text) — OVH Subsidiary. Your account country for orders, for example FR, GB, DE, CA or US. Leave empty to match the region.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
