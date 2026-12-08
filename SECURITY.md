# Kebijakan keamanan

[English below](#security-policy)

## Melaporkan celah keamanan

Kirim laporan ke dukungan@slorog.id dengan subjek yang diawali `Keamanan:`. Laporan boleh dalam bahasa Indonesia atau Inggris. Jangan mengungkapkannya di tempat publik sebelum perbaikannya terbit.

Sertakan:

- versi Slorog Mandiri (`sudo pos-deploy --status`) atau versi aplikasi kasir;
- langkah untuk mengulanginya dan dampaknya;
- bukti yang aman dibagikan.

Jangan mengirim `/etc/pos/secrets.json`, kata sandi, atau data pelanggan.

## Yang Anda terima

- Tanda terima paling lambat 3 hari kerja.
- Penilaian dan tingkat keparahan paling lambat 7 hari.
- Kabar paling sedikit tiap 14 hari sampai perbaikannya terbit.
- Pengungkapan terkoordinasi: bawaannya 90 hari sejak laporan, bisa lebih cepat atau lebih lama atas kesepakatan.
- Nama Anda di catatan rilis perbaikannya, bila Anda setuju. Belum ada imbalan uang.

## Cakupan

Pemasang `pos-install`, image `ghcr.io/slorog/mandiri/*`, aplikasi kasir Slorog, dan layanan lisensi `api.slorog.id`.

Di luar cakupan: serangan DoS volumetrik, rekayasa sosial dan phishing, akses fisik, layanan pihak ketiga, temuan tanpa dampak keamanan nyata, dan pengujian terhadap data atau server orang lain. Ujilah di instalasi Anda sendiri.

## Pengujian beritikad baik

Kami tidak akan menempuh jalur hukum atas pengujian beritikad baik yang mengikuti kebijakan ini, yaitu tidak mengakses lebih dari yang perlu, tidak mengubah atau merusak data, segera melapor, dan tidak menyebarkan data. Kami tidak dapat mengikat pihak lain atau aparat penegak hukum.

## Versi yang menerima perbaikan

Perbaikan keamanan terbit sebagai rilis baru di [halaman rilis](https://github.com/slorog/mandiri/releases) dan dipasang dengan `sudo pos-deploy vX.Y.Z` (panduan [Memperbarui](panduan/pembaruan.md)). Pakailah rilis terbaru.

---

# Security policy

## Reporting a vulnerability

E-mail dukungan@slorog.id with a subject that starts with `Keamanan:`. Reports may be in Indonesian or English. Do not disclose the issue publicly before a fix is released.

Include:

- the Slorog Mandiri version (`sudo pos-deploy --status`) or the till app version;
- the steps to reproduce it and its impact;
- evidence that is safe to share.

Do not send `/etc/pos/secrets.json`, passwords, or customer data.

## What to expect

- An acknowledgement within 3 working days.
- Triage and a severity rating within 7 days.
- An update at least every 14 days until the fix is released.
- Coordinated disclosure: 90 days from the report by default, shorter or longer by agreement.
- Credit in the release notes of the fix, if you agree. There is no monetary reward yet.

## Scope

The installer `pos-install`, the images `ghcr.io/slorog/mandiri/*`, the Slorog till app, and the licence service `api.slorog.id`.

Out of scope: volumetric DoS, social engineering and phishing, physical access, third-party services, findings without a real security impact, and testing against anyone else's data or servers. Test on your own installation.

## Good-faith testing

We will not take legal action against good-faith testing that follows this policy: access no more than needed, do not change or destroy data, report promptly, and do not disclose data. We cannot bind third parties or law enforcement.

## Supported versions

Security fixes ship as new releases on the [releases page](https://github.com/slorog/mandiri/releases) and are installed with `sudo pos-deploy vX.Y.Z` (guide [Memperbarui](panduan/pembaruan.md), in Indonesian). Use the latest release.
