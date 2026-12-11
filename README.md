<a href="https://www.ozkanozcan.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ozkanozcan/ozkanozcan/main/dark_mode.svg">
    <img alt="Özkan Özcan - Laravel and PHP developer, white-label partner for agencies" src="https://raw.githubusercontent.com/ozkanozcan/ozkanozcan/main/light_mode.svg">
  </picture>
</a>

<p align="left"><a href="https://www.ozkanozcan.com/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ozkanozcan/ozkanozcan/main/link_1_dark.svg"><img alt="Website" width="33.3%" src="https://raw.githubusercontent.com/ozkanozcan/ozkanozcan/main/link_1_light.svg"></picture></a><a href="https://x.com/ozkanozcan"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ozkanozcan/ozkanozcan/main/link_2_dark.svg"><img alt="X / Twitter" width="33.3%" src="https://raw.githubusercontent.com/ozkanozcan/ozkanozcan/main/link_2_light.svg"></picture></a><a href="mailto:ozkanozcan@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ozkanozcan/ozkanozcan/main/link_3_dark.svg"><img alt="Email" width="33.3%" src="https://raw.githubusercontent.com/ozkanozcan/ozkanozcan/main/link_3_light.svg"></picture></a></p>

I build and maintain Laravel and PHP applications, mostly as a white-label development partner for agencies: the agency keeps the brand and the client, I design, build and run the software behind it. About 30 years in design and software; today my stack is Laravel, PostgreSQL and Linux servers. I also port Laravel packages to Rust and Go (OzSuite) and help teams move Laravel services to [Laravel Rust and Laravel Go](https://ozkanozcan.com/laravel-rust/).

### Engineering notes

Short, tested write-ups of problems I have solved in production. Each one explains the failure, the design decisions and the trade-offs, with tests.

**Data and reliability**
- [Zero-downtime PostgreSQL migrations in Laravel](https://gist.github.com/ozkanozcan/e2a48ca3cd0d48ff5492ff7b571f9cd4) - expand/contract, lock_timeout, concurrent indexes, batched backfills
- [Transactional outbox in Laravel + PostgreSQL](https://gist.github.com/ozkanozcan/f4473b6acd9d991dbb8b96d66fa121be) - SKIP LOCKED relay, leases, retries, idempotent consumers
- [Money and VAT in PHP](https://gist.github.com/ozkanozcan/d30abc7ca368f1d730cab572571d3d44) - integer minor units, rounding policy, allocation without losing a cent
- [Idempotent payment webhooks](https://gist.github.com/ozkanozcan/b870b7107036e914a628013a69962b86) - HMAC, replay protection, unique event ids
- [Reliable queue jobs](https://gist.github.com/ozkanozcan/91716533b9acc6b2a8428daa1fb17ed0) - uniqueness, overlap, backoff, batches

**Architecture and quality**
- [Multi-tenant Laravel with one database](https://gist.github.com/ozkanozcan/fb947d512931688c927250031efda852) - global scope, tenant context, queue jobs
- [Strict Eloquent and N+1 prevention](https://gist.github.com/ozkanozcan/3f6287c792426811fb1c4193f2226465) - query count tests, chunkById vs lazyById
- [Architecture tests, Larastan and CI](https://gist.github.com/ozkanozcan/1afa6eae8382f0207c1beadffb3632b5) - Pest arch rules, PHPStan level 8, GitHub Actions
- [Legacy PHP to Laravel 12 upgrade playbook](https://gist.github.com/ozkanozcan/0e803890fe90b35ca93efdf410415481) - characterization tests, Rector, risky areas

**Operations and agency work**
- [Laravel zero-downtime deploy script](https://gist.github.com/ozkanozcan/07adf7971ec22b633d06d66fcfcba69b) and [Nginx config](https://gist.github.com/ozkanozcan/d36c47f6b4f68c261d66b4ad8c91307c)
- [Laravel and PostgreSQL tips](https://gist.github.com/ozkanozcan/2cb24d51d982e4da7e26f9bb0217a5e2)
- [White-label Laravel delivery checklist for agencies](https://gist.github.com/ozkanozcan/d194d5833e29ce640aca3b5204b34de7)
- [OzSuite index: Laravel package ports for Rust and Go](https://gist.github.com/ozkanozcan/43ea2dcf1c76e8c195eebfbad2bb7a13)


### Open Source Contributions

[![Kestra](https://img.shields.io/badge/1st%20PR%20MERGED-KESTRA-1F232C?style=for-the-badge&logo=github&logoColor=200062&labelColor=CDC5FF)](https://kestra.io/community?from=github-badge)

- **[Kestra](https://github.com/kestra-io/kestra/pull/23241)** - Turkish as a supported UI language
- **[LocalAI](https://github.com/mudler/LocalAI/pull/13519)** - Turkish translation for the React UI and add-ons
- **[FastGPT](https://github.com/labring/FastGPT/pull/8549)** - Turkish (tr-TR) translation
- **[smcFanControl](https://github.com/wolffcatskyy/smcFanControl/pull/33)** - Turkish translation update
- **[numberToWords](https://github.com/ardabalkandev/numberToWords/pull/1)** - language-specific number terms moved to external language files
- **[Shopper](https://github.com/shopperlabs/shopper/pull/103)** - Turkish translation
- **[Air Datepicker](https://github.com/t1m0n/air-datepicker/pull/447)** - Turkish translation
- **[MonitorControl](https://github.com/MonitorControl/MonitorControl/pull/699)** - Turkish translation ([#699](https://github.com/MonitorControl/MonitorControl/pull/699), [#737](https://github.com/MonitorControl/MonitorControl/pull/737))

### Laravel Rust Packages

**[OzSuite](https://github.com/ozkanozcan/laravel-rust-packages)** - open-source packages for Laravel Rust: notification channels (Telegram, WhatsApp, Twilio, NetGSM, İleti Merkezi, Mutlucell, FCM), mail drivers, payments (PayPal, Mollie, PayTR), captcha, HTML purifier, QR codes and barcodes, GeoIP and geocoding, Sqids/Hashids, roles and permissions, GraphQL, model tools (revisions, filters, query cache), breadcrumbs, slugs and 404 redirects.

### Go Packages

**[OzSuite for Go](https://github.com/ozkanozcan/ozsuite-go)** - the same family for Go and Laravel Go: notification channels (Telegram, WhatsApp, Twilio, NetGSM, İleti Merkezi, Mutlucell, FCM), payments (PayPal, Mollie), captcha, HTML purifier, QR codes and barcodes, GeoIP and geocoding, roles and permissions, GraphQL, model tools and Turkey location data. Standard-library core modules for any Go app, with thin Laravel Go adapters.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ozkanozcan/ozkanozcan/main/pacman_dark.svg">
  <img alt="Pac-Man eating my contribution graph" src="https://raw.githubusercontent.com/ozkanozcan/ozkanozcan/main/pacman_light.svg">
</picture>
