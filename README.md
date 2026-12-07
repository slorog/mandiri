# Slorog Mandiri

Slorog Mandiri adalah POS kasir Slorog yang berjalan di server Anda sendiri. Back-office dibuka di peramban, kasir berjalan di HP Android dan tetap menjual saat internet putus. Data toko disimpan di server Anda dan tidak dikirim ke Slorog.

Versi: v0.1.0-rc.29

## Syarat server

- VPS atau server cloud dengan Ubuntu 24.04, amd64 atau arm64.
- RAM minimal 4 GB dan ruang disk bebas minimal 40 GB.
- Domain dengan dua record A ke IP server itu, misalnya `pos.perusahaan.co.id` (back-office) dan `api.pos.perusahaan.co.id` (kasir).
- Port 80 dan 443 terbuka dari internet. HTTPS dari Let's Encrypt diurus pemasang.
- Koneksi keluar ke repositori paket Ubuntu, `github.com` dan `ghcr.io` (cosign dan image), Let's Encrypt, `api.slorog.id` (lisensi), dan endpoint S3 bila dipakai.
- Disarankan: bucket S3 untuk cadangan di luar server (misalnya Backblaze B2, Wasabi, IDrive e2, atau MinIO di kantor Anda).

## Harga dan lisensi

- Rp139.000 per outlet per bulan. Jumlah kasir per outlet bebas.
- Lisensi uji 30 hari tanpa biaya. Mintalah lewat dukungan@slorog.id.
- Server Anda memeriksa lisensinya ke `api.slorog.id` tiap jam. Yang terkirim hanya data lisensi: kode lisensi, ID dan kunci publik instalasi, jumlah usaha, outlet, dan kasir aktif, versi, serta jam server. Penjualan, produk, pelanggan, dan akun tidak pernah terkirim.
- Tujuh hari sebelum langganan habis, back-office menampilkan peringatan. Sesudah habis ada tenggang 14 hari. Sesudah itu toko ditangguhkan dengan data utuh, dan langsung aktif lagi begitu diperpanjang.

Ketentuan pemakaian ada di perjanjian lisensi yang Anda tanda tangani. Berkas di repo ini diatur oleh [LISENSI.md](LISENSI.md).

## Mengunduh pemasang

Di server, sebagai pengguna dengan sudo:

```
curl -fsSLO https://raw.githubusercontent.com/slorog/mandiri/v0.1.0-rc.29/pos-install
curl -fsSLO https://raw.githubusercontent.com/slorog/mandiri/v0.1.0-rc.29/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
chmod +x pos-install
```

`sha256sum -c` harus mencetak `pos-install: OK`. Pemasang memeriksa tanda tangan setiap image dengan kunci publik Slorog sebelum memasangnya.

## Aplikasi kasir

Kasir Slorog berjalan di HP atau tablet Android 7 ke atas. APK untuk versi ini ada di halaman rilisnya:

https://github.com/slorog/mandiri/releases/download/v0.1.0-rc.29/slorog-kasir-v0.1.0-rc.29.apk

Untuk memeriksanya di laptop, unduh APK dan `SHA256SUMS` ke satu folder:

```
curl -fsSLO https://github.com/slorog/mandiri/releases/download/v0.1.0-rc.29/slorog-kasir-v0.1.0-rc.29.apk
curl -fsSLO https://raw.githubusercontent.com/slorog/mandiri/v0.1.0-rc.29/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

Di Mac pakai `shasum -a 256 -c --ignore-missing SHA256SUMS`. Hasilnya harus `slorog-kasir-v0.1.0-rc.29.apk: OK`.

Untuk memasang, salin APK ke HP lewat kabel USB, Google Drive, atau pesan ke diri sendiri. Buka berkasnya di HP, izinkan "Instal aplikasi tidak dikenal", lalu pilih Instal. Bila Play Protect memperingatkan, pilih Detail lalu "Tetap instal". Versi baru dipasang di atas yang lama dan data di HP tetap ada.

## Panduan

1. [Memasang](panduan/pasang.md)
2. [Memperbarui](panduan/pembaruan.md)
3. [Cadangan dan pemulihan](panduan/cadangan-pemulihan.md)
4. [Mengatasi masalah](panduan/masalah.md)

## Dukungan

Surel ke dukungan@slorog.id. Sertakan paket diagnosis dari `sudo pos-diag` (panduan [masalah](panduan/masalah.md)). Jangan pernah mengirim `/etc/pos/secrets.json`.
