<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/aset/logo-gelap.svg">
    <img src=".github/aset/logo-terang.svg" alt="Slorog" width="280">
  </picture>
</p>

<p align="center">
  <strong>A safe till, a calm business.</strong><br>
  Point of sale for shops, cafés, and warungs that runs on your own server.
</p>

<p align="center">
  <a href="https://github.com/slorog/mandiri/releases/latest"><img src="https://img.shields.io/github/v/release/slorog/mandiri?include_prereleases&label=release&color=7B1E3C" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/server-Ubuntu_24.04_%C2%B7_amd64_%7C_arm64-555" alt="Server: Ubuntu 24.04, amd64 or arm64">
  <img src="https://img.shields.io/badge/till-Android_7%2B-555" alt="Till: Android 7 or later">
</p>

<p align="center"><a href="README.md">Bahasa Indonesia</a> · <strong>English</strong></p>

<p align="center">
  <img src=".github/aset/dasbor.png" alt="The Slorog back office dashboard: seven-day revenue by payment method, items that need attention, and the cash drawer of each shift" width="900">
</p>

Slorog Mandiri is the edition of Slorog that you install on your own server. The back office runs in a web browser. The till runs on Android phones and tablets and keeps selling when the internet is down. Store data stays on your server and is never sent to Slorog.

This repository holds the installer `pos-install`, the guides for IT teams, and the public key to verify the images. The till app is on the [releases page](https://github.com/slorog/mandiri/releases). This page describes version **v0.1.0-rc.39**.

The product and the guides are in Indonesian.

## At a glance

- **Keeps selling offline.** For up to 7 days without internet, sales are stored on the till and reach the server once it is back online. In our test, 450 offline sales over 72 hours (on a sped-up device clock) arrived as exactly 450 on the server, even with the queue sent three times.
- **Prices and taxes add up.** The till and the server share one pricing engine for VAT (PPN), PBJT, service charge, and rounding, so the receipt matches the report.
- **Your data stays on your server.** Sales, products, customers, and accounts are never sent to Slorog. The server sends licence data only, and the till sends crash reports without personal data.
- **One command to install.** `pos-install` sets up Docker, HTTPS from Let's Encrypt, the firewall, and backups. It checks the signature of every image before installing it.
- **Encrypted backups.** Weekly full backups, daily differentials, and continuous WAL, encrypted with AES-256 before they leave for your own S3 bucket.
- **Updates that roll back.** `pos-deploy` makes a restore point before migrating and returns to the previous version by itself when a step fails.

## Features

**Till on Android**

- Sell from the catalogue, or scan barcodes with the camera, a USB scanner, or a Bluetooth scanner.
- Held orders, discounts, and voids approved by a supervisor.
- Payment by cash, the shop's printed QRIS, bank transfer, or debit/credit card, with a reference number for non-cash payments.
- Receipts on Bluetooth 58 mm thermal printers, and kitchen and bar tickets for cafés and warungs.
- Each cashier signs in with their own PIN, and every sale records its cashier. The drawer is counted per shift: at shift close the cashier counts it without seeing the expected amount.

**Back office in the browser**

- A dashboard of revenue by payment method and of what needs attention today.
- A catalogue with variants, SKUs, and barcodes, and CSV import.
- Stock: goods received, stock out, stock counts, and stock cards.
- Shifts and the cash drawer: cash in and cash out with approval limits, and the difference.
- Sales reports by day and by payment method. The daily summary downloads as CSV.
- Staff, till devices, two-step verification (TOTP), and a security log.
- Several outlets on one server. The owner adds them, up to the number of outlets in the licence.
- The owner can download the shop's data (catalogue, sales, shifts and cash, stock) as CSV files in one ZIP.

<table>
  <tr>
    <td width="50%"><img src=".github/aset/produk.png" alt="Product list with categories, SKUs, barcodes, and variant prices"><br><sub>Catalogue with variants, SKUs, and barcodes</sub></td>
    <td width="50%"><img src=".github/aset/struk.png" alt="Four receipt designs with a preview of each"><br><sub>Receipt designs for 58 mm thermal printers</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/aset/shift.png" alt="Shift details: opening cash, cash sales, cash in and out, and the difference"><br><sub>The cash drawer of each shift, down to the difference</sub></td>
    <td width="50%"><img src=".github/aset/dapur.png" alt="F&amp;B mode settings: kitchen tickets and the printer route of each category"><br><sub>Kitchen and bar tickets by category</sub></td>
  </tr>
</table>

<sub>The screenshots use sample data. The interface is in Indonesian.</sub>

## How it works

```mermaid
flowchart LR
  kasir["Android till"]
  peramban["Back office in a browser"]
  subgraph server["Your server"]
    caddy["Caddy, HTTPS"]
    web["Back office"]
    api["Slorog API"]
    db[("PostgreSQL")]
  end
  bucket[("Your S3 bucket")]
  lisensi["api.slorog.id"]
  sentry["Sentry"]
  kasir -->|"api.pos.perusahaan.co.id"| caddy
  peramban -->|"pos.perusahaan.co.id"| caddy
  caddy --> web
  caddy --> api
  web --> api
  api --> db
  db -.->|"encrypted backups"| bucket
  api -.->|"licence data, hourly"| lisensi
  kasir -.->|"crash reports"| sentry
```

Every service runs on your server as a Docker container. The till stores each sale on the device first, then sends it to the API. The server contacts Slorog only for the licence, through `api.slorog.id`. The till sends crash reports to Sentry.

## Getting started

### Server requirements

- A VPS or cloud server with Ubuntu 24.04, amd64 or arm64.
- At least 4 GB of RAM and 40 GB of free disk space.
- A domain with two A records to that server, for example `pos.perusahaan.co.id` (back office) and `api.pos.perusahaan.co.id` (till).
- Ports 80 and 443 open to the internet. The installer obtains HTTPS certificates from Let's Encrypt.
- Outbound access to the Ubuntu package mirrors, `github.com` and `ghcr.io` (cosign and the images), Let's Encrypt, `api.slorog.id` (licence), and your S3 endpoint if you use one.
- Recommended: an S3 bucket for off-server backups (for example Backblaze B2, Wasabi, IDrive e2, or MinIO in your office).

### Downloading the installer

On the server, as a user with sudo:

```
curl -fsSLO https://raw.githubusercontent.com/slorog/mandiri/v0.1.0-rc.39/pos-install
curl -fsSLO https://raw.githubusercontent.com/slorog/mandiri/v0.1.0-rc.39/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
chmod +x pos-install
```

`sha256sum -c` must print `pos-install: OK`. The installer checks the signature of every image with the Slorog public key before installing it.

### Installing

Slorog sends you a licence code of the form `SLRG-XXXXX-XXXXX-XXXXX-XXXXX`. Run the installer inside `tmux` so that a dropped SSH session does not stop it:

```
tmux new -s slorog
sudo ./pos-install --versi v0.1.0-rc.39 --domain pos.perusahaan.co.id --email it@perusahaan.co.id \
     --kode SLRG-XXXXX-XXXXX-XXXXX-XXXXX --organisasi "Business Name" --nama-pemilik "Owner Name" \
     --s3-endpoint s3.contoh-penyedia.com --s3-region us-east-1 --s3-bucket bucket-name \
     --s3-kredensial-file /root/s3-kredensial
```

Installation takes about 30 minutes. The bucket set-up, the other options, and the first steps afterwards are in the guide [Memasang](panduan/pasang.md) (installing, in Indonesian).

## Till app

The Slorog till runs on Android 7 or later. The APK of this version is on its release page:

https://github.com/slorog/mandiri/releases/download/v0.1.0-rc.39/slorog-kasir-v0.1.0-rc.39.apk

To verify it on a laptop, download the APK and `SHA256SUMS` into one folder:

```
curl -fsSLO https://github.com/slorog/mandiri/releases/download/v0.1.0-rc.39/slorog-kasir-v0.1.0-rc.39.apk
curl -fsSLO https://raw.githubusercontent.com/slorog/mandiri/v0.1.0-rc.39/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

On a Mac use `shasum -a 256 -c --ignore-missing SHA256SUMS`. It must print `slorog-kasir-v0.1.0-rc.39.apk: OK`.

To install it, copy the APK to the phone by USB cable, Google Drive, or a message to yourself. Open the file on the phone, allow "Install unknown apps", and choose Install. If Play Protect warns you, choose Details, then "Install anyway". A new version installs over the old one and keeps the data on the phone.

## Pricing and licence

- IDR 139,000 per outlet per month, with any number of tills per outlet.
- A free 30-day trial licence. Ask for one at dukungan@slorog.id.
- Your server checks its licence with `api.slorog.id` every hour. Only licence data is sent: the licence code, the ID and public key of the installation, the number of businesses, outlets, and active tills, the version, and the server clock. Sales, products, customers, and accounts are never sent.
- The till sends crash reports to Sentry so that errors can be fixed: the error trace, the app version, the Android model and version, the time, a random installation ID, and app sessions. They are filtered to exclude names, contact details, transaction contents, and screenshots.
- Seven days before the subscription ends, the back office shows a warning. A 14-day grace period follows the end. After that the store is suspended with its data intact, and it resumes as soon as the subscription is renewed.

The terms of use are in the licence agreement you sign. The files in this repository are governed by [LISENSI.md](LISENSI.md) (in Indonesian).

## Verifying the images

The installer and `pos-deploy` check the signature of every image before running it. Your security team can check them too, with [cosign](https://github.com/sigstore/cosign) and the public key in this repository:

```
curl -fsSLO https://raw.githubusercontent.com/slorog/mandiri/v0.1.0-rc.39/cosign.pub
cosign verify --key cosign.pub --insecure-ignore-tlog -a pos.image=pos-api -a pos.version=v0.1.0-rc.39 ghcr.io/slorog/mandiri/pos-api:v0.1.0-rc.39
cosign verify --key cosign.pub --insecure-ignore-tlog -a pos.image=pos-web -a pos.version=v0.1.0-rc.39 ghcr.io/slorog/mandiri/pos-web:v0.1.0-rc.39
cosign verify --key cosign.pub --insecure-ignore-tlog -a pos.image=pos-deploy -a pos.version=v0.1.0-rc.39 ghcr.io/slorog/mandiri/pos-deploy:v0.1.0-rc.39
```

The images are signed with the Slorog key and not recorded in the Rekor transparency log, so cosign needs `--insecure-ignore-tlog`. The key in `cosign.pub` is what vouches for them. Each signature also names the image and its version (`pos.image`, `pos.version`), so an older image signed in its day but put under a newer version tag is refused.

## Guides (in Indonesian)

| Guide | Covers |
|---|---|
| [Memasang](panduan/pasang.md) (installing) | Server, DNS, backup bucket, the installer, and the first steps in the back office |
| [Pemakaian harian: pemilik](panduan/pemilik.md) (daily use, owners) | The dashboard, sales, shifts and cash, stock, reports, and shop settings in the back office |
| [Pemakaian harian: kasir](panduan/kasir.md) (daily use, cashiers) | Signing in with a PIN, opening a shift, selling, payment, receipts, tables and waiters, working offline, and closing the shift on the till |
| [Memperbarui](panduan/pembaruan.md) (updating) | Updating with `pos-deploy` and returning to the previous version |
| [Cadangan dan pemulihan](panduan/cadangan-pemulihan.md) (backup and restore) | The backup schedule, buckets, restore drills, and moving to a new VPS |
| [Mengatasi masalah](panduan/masalah.md) (troubleshooting) | HTTPS, the licence, backups, and the diagnostic bundle |

## Support

E-mail dukungan@slorog.id. Attach the diagnostic bundle from `sudo pos-diag` (guide [masalah](panduan/masalah.md)). Never send `/etc/pos/secrets.json`.

Report security vulnerabilities privately as described in [SECURITY.md](SECURITY.md).
