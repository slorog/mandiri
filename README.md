<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/aset/logo-gelap.svg">
    <img src=".github/aset/logo-terang.svg" alt="Slorog" width="280">
  </picture>
</p>

<p align="center">
  <strong>Laci aman, usaha tenang.</strong><br>
  POS kasir untuk toko, kafe, dan warung yang berjalan di server Anda sendiri.
</p>

<p align="center">
  <a href="https://github.com/slorog/mandiri/releases/latest"><img src="https://img.shields.io/github/v/release/slorog/mandiri?include_prereleases&label=rilis&color=7B1E3C" alt="Rilis terbaru"></a>
  <img src="https://img.shields.io/badge/server-Ubuntu_24.04_%C2%B7_amd64_%7C_arm64-555" alt="Server: Ubuntu 24.04, amd64 atau arm64">
  <img src="https://img.shields.io/badge/kasir-Android_7%2B-555" alt="Kasir: Android 7 ke atas">
</p>

<p align="center"><strong>Bahasa Indonesia</strong> · <a href="README.en.md">English</a></p>

<p align="center">
  <img src=".github/aset/dasbor.png" alt="Dasbor back-office Slorog: omzet tujuh hari per metode bayar, hal yang perlu perhatian, dan kas laci tiap shift" width="900">
</p>

Slorog Mandiri adalah edisi Slorog yang Anda pasang di server sendiri. Back-office dibuka di peramban. Kasir berjalan di HP atau tablet Android dan tetap menjual saat internet putus. Data toko disimpan di server Anda dan tidak dikirim ke Slorog.

Repo ini memuat pemasang `pos-install`, panduan untuk tim IT, dan kunci publik untuk memeriksa image. Aplikasi kasir ada di [halaman rilis](https://github.com/slorog/mandiri/releases). Versi pada halaman ini: **v0.1.0-rc.39**.

## Sekilas

- **Tetap menjual saat internet putus.** Sampai 7 hari tanpa internet, penjualan tersimpan di HP kasir dan terkirim ke server begitu tersambung lagi. Dalam uji kami, 450 penjualan luring sepanjang 72 jam (jam perangkat dipercepat) tercatat tepat 450 di server, walau antreannya dikirim ulang tiga kali.
- **Harga dan pajak tepat.** Kasir dan server memakai mesin harga yang sama untuk PPN, PBJT, biaya layanan, dan pembulatan, jadi angka di struk sama dengan angka di laporan.
- **Data tetap di server Anda.** Penjualan, produk, pelanggan, dan akun tidak pernah dikirim ke Slorog. Server hanya mengirim data lisensi, dan aplikasi kasir hanya mengirim laporan crash tanpa data pribadi.
- **Satu perintah untuk memasang.** `pos-install` menyiapkan Docker, HTTPS dari Let's Encrypt, firewall, dan cadangan. Tanda tangan setiap image diperiksa sebelum dipasang.
- **Cadangan terenkripsi.** Cadangan penuh mingguan, diferensial harian, dan WAL terus-menerus. Semuanya dienkripsi AES-256 sebelum dikirim ke bucket S3 milik Anda.
- **Pembaruan yang bisa mundur.** `pos-deploy` membuat titik pemulihan sebelum migrasi dan kembali sendiri ke versi sebelumnya bila ada langkah yang gagal.

## Fitur

**Kasir di Android**

- Jual dari katalog, atau pindai barcode dengan kamera, pemindai USB, atau pemindai Bluetooth.
- Pesanan tertahan, diskon, dan pembatalan dengan persetujuan atasan.
- Bayar tunai, QRIS cetak milik toko, transfer bank, atau kartu debit/kredit, dengan nomor referensi untuk yang nontunai.
- Struk di printer termal Bluetooth 58 mm, serta tiket dapur dan bar untuk kafe dan warung.
- Setiap kasir masuk dengan PIN sendiri, dan setiap penjualan mencatat kasirnya. Kas laci dihitung per shift: saat tutup shift, kasir menghitung uang di laci tanpa melihat angka perkiraan.

**Back-office di peramban**

- Dasbor omzet per metode bayar, beserta hal yang perlu perhatian hari ini.
- Katalog dengan varian, SKU, dan barcode, serta impor CSV.
- Stok: penerimaan barang, stok keluar, opname, dan kartu stok.
- Shift dan kas laci: kas masuk dan kas keluar dengan batas persetujuan, serta selisihnya.
- Laporan penjualan per hari dan per metode bayar. Rekap harian bisa diunduh sebagai CSV.
- Staf, perangkat kasir, verifikasi dua langkah (TOTP), dan riwayat keamanan.
- Banyak outlet dalam satu server. Pemilik menambah outlet sendiri, sebanyak jumlah outlet di lisensinya.
- Data toko (katalog, penjualan, shift dan kas, stok) bisa diunduh pemilik sebagai CSV dalam satu berkas ZIP.

<table>
  <tr>
    <td width="50%"><img src=".github/aset/produk.png" alt="Daftar produk dengan kategori, SKU, barcode, dan harga varian"><br><sub>Katalog dengan varian, SKU, dan barcode</sub></td>
    <td width="50%"><img src=".github/aset/struk.png" alt="Empat desain struk dengan pratinjau isinya"><br><sub>Desain struk untuk printer termal 58 mm</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/aset/shift.png" alt="Rincian shift: kas awal, penjualan tunai, kas masuk dan keluar, serta selisih"><br><sub>Kas laci per shift, sampai selisihnya</sub></td>
    <td width="50%"><img src=".github/aset/dapur.png" alt="Pengaturan mode F&amp;B: tiket dapur dan rute printer per kategori"><br><sub>Tiket dapur dan bar per kategori</sub></td>
  </tr>
</table>

<sub>Tangkapan layar memakai data contoh.</sub>

## Cara kerja

```mermaid
flowchart LR
  kasir["HP kasir Android"]
  peramban["Back-office di peramban"]
  subgraph server["Server Anda"]
    caddy["Caddy, HTTPS"]
    web["Back-office"]
    api["API Slorog"]
    db[("PostgreSQL")]
  end
  bucket[("Bucket S3 Anda")]
  lisensi["api.slorog.id"]
  sentry["Sentry"]
  kasir -->|"api.pos.perusahaan.co.id"| caddy
  peramban -->|"pos.perusahaan.co.id"| caddy
  caddy --> web
  caddy --> api
  web --> api
  api --> db
  db -.->|"cadangan terenkripsi"| bucket
  api -.->|"data lisensi, tiap jam"| lisensi
  kasir -.->|"laporan crash"| sentry
```

Semua layanan berjalan di server Anda sebagai kontainer Docker. Kasir menyimpan penjualan di HP lebih dulu, lalu mengirimnya ke API. Server menghubungi Slorog hanya untuk lisensi, lewat `api.slorog.id`. Aplikasi kasir mengirim laporan crash ke Sentry.

## Mulai

### Syarat server

- VPS atau server cloud dengan Ubuntu 24.04, amd64 atau arm64.
- RAM minimal 4 GB dan ruang disk bebas minimal 40 GB.
- Domain dengan dua record A ke IP server itu, misalnya `pos.perusahaan.co.id` (back-office) dan `api.pos.perusahaan.co.id` (kasir).
- Port 80 dan 443 terbuka dari internet. HTTPS dari Let's Encrypt diurus pemasang.
- Koneksi keluar ke repositori paket Ubuntu, `github.com` dan `ghcr.io` (cosign dan image), Let's Encrypt, `api.slorog.id` (lisensi), dan endpoint S3 bila dipakai.
- Disarankan: bucket S3 untuk cadangan di luar server (misalnya Backblaze B2, Wasabi, IDrive e2, atau MinIO di kantor Anda).

### Mengunduh pemasang

Di server, sebagai pengguna dengan sudo:

```
curl -fsSLO https://raw.githubusercontent.com/slorog/mandiri/v0.1.0-rc.39/pos-install
curl -fsSLO https://raw.githubusercontent.com/slorog/mandiri/v0.1.0-rc.39/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
chmod +x pos-install
```

`sha256sum -c` harus mencetak `pos-install: OK`. Pemasang memeriksa tanda tangan setiap image dengan kunci publik Slorog sebelum memasangnya.

### Memasang

Kode lisensi berbentuk `SLRG-XXXXX-XXXXX-XXXXX-XXXXX` dikirim Slorog. Jalankan pemasang di dalam `tmux` supaya tidak terputus bila SSH putus:

```
tmux new -s slorog
sudo ./pos-install --versi v0.1.0-rc.39 --domain pos.perusahaan.co.id --email it@perusahaan.co.id \
     --kode SLRG-XXXXX-XXXXX-XXXXX-XXXXX --organisasi "Nama Usaha" --nama-pemilik "Nama Pemilik" \
     --s3-endpoint s3.contoh-penyedia.com --s3-region us-east-1 --s3-bucket nama-bucket \
     --s3-kredensial-file /root/s3-kredensial
```

Pemasangan memakan sekitar 30 menit. Persiapan bucket, opsi lain, dan langkah sesudahnya ada di panduan [Memasang](panduan/pasang.md).

## Aplikasi kasir

Kasir Slorog berjalan di HP atau tablet Android 7 ke atas. APK untuk versi ini ada di halaman rilisnya:

https://github.com/slorog/mandiri/releases/download/v0.1.0-rc.39/slorog-kasir-v0.1.0-rc.39.apk

Untuk memeriksanya di laptop, unduh APK dan `SHA256SUMS` ke satu folder:

```
curl -fsSLO https://github.com/slorog/mandiri/releases/download/v0.1.0-rc.39/slorog-kasir-v0.1.0-rc.39.apk
curl -fsSLO https://raw.githubusercontent.com/slorog/mandiri/v0.1.0-rc.39/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

Di Mac pakai `shasum -a 256 -c --ignore-missing SHA256SUMS`. Hasilnya harus `slorog-kasir-v0.1.0-rc.39.apk: OK`.

Untuk memasang, salin APK ke HP lewat kabel USB, Google Drive, atau pesan ke diri sendiri. Buka berkasnya di HP, izinkan "Instal aplikasi tidak dikenal", lalu pilih Instal. Bila Play Protect memperingatkan, pilih Detail lalu "Tetap instal". Versi baru dipasang di atas yang lama dan data di HP tetap ada.

## Harga dan lisensi

- Rp139.000 per outlet per bulan. Jumlah kasir per outlet bebas.
- Lisensi uji 30 hari tanpa biaya. Mintalah lewat dukungan@slorog.id.
- Server Anda memeriksa lisensinya ke `api.slorog.id` tiap jam. Yang terkirim hanya data lisensi: kode lisensi, ID dan kunci publik instalasi, jumlah usaha, outlet, dan kasir aktif, versi, serta jam server. Penjualan, produk, pelanggan, dan akun tidak pernah terkirim.
- Aplikasi kasir mengirim laporan crash ke Sentry agar galatnya bisa diperbaiki: jejak galat, versi aplikasi, model dan versi Android, waktu, ID instalasi acak, dan sesi aplikasi. Laporan itu disaring tanpa nama, kontak, isi transaksi, atau tangkapan layar.
- Tujuh hari sebelum langganan habis, back-office menampilkan peringatan. Sesudah habis ada tenggang 14 hari. Sesudah itu toko ditangguhkan dengan data utuh, dan langsung aktif lagi begitu diperpanjang.

Ketentuan pemakaian ada di perjanjian lisensi yang Anda tanda tangani. Berkas di repo ini diatur oleh [LISENSI.md](LISENSI.md).

## Memeriksa keaslian image

Pemasang dan `pos-deploy` memeriksa tanda tangan setiap image sebelum menjalankannya. Tim keamanan Anda bisa memeriksanya sendiri dengan [cosign](https://github.com/sigstore/cosign) dan kunci publik di repo ini:

```
curl -fsSLO https://raw.githubusercontent.com/slorog/mandiri/v0.1.0-rc.39/cosign.pub
cosign verify --key cosign.pub --insecure-ignore-tlog -a pos.image=pos-api -a pos.version=v0.1.0-rc.39 ghcr.io/slorog/mandiri/pos-api:v0.1.0-rc.39
cosign verify --key cosign.pub --insecure-ignore-tlog -a pos.image=pos-web -a pos.version=v0.1.0-rc.39 ghcr.io/slorog/mandiri/pos-web:v0.1.0-rc.39
cosign verify --key cosign.pub --insecure-ignore-tlog -a pos.image=pos-deploy -a pos.version=v0.1.0-rc.39 ghcr.io/slorog/mandiri/pos-deploy:v0.1.0-rc.39
```

Image ditandatangani dengan kunci Slorog dan tidak dicatat di log transparansi Rekor. Karena itu cosign perlu `--insecure-ignore-tlog`. Keasliannya dijamin oleh kunci di `cosign.pub`. Tanda tangan juga memuat nama image dan versinya (`pos.image`, `pos.version`), sehingga image lama yang ditandatangani sah tetapi dipasang di bawah tag versi baru ditolak.

## Panduan

| Panduan | Isi |
|---|---|
| [Memasang](panduan/pasang.md) | Server, DNS, bucket cadangan, pemasang, dan langkah pertama di back-office |
| [Pemakaian harian: pemilik](panduan/pemilik.md) | Dasbor, transaksi, shift dan kas, stok, laporan, dan pengaturan toko di back-office |
| [Pemakaian harian: kasir](panduan/kasir.md) | Masuk dengan PIN, buka shift, menjual, bayar, struk, meja dan pelayan, saat internet putus, dan tutup shift di HP kasir |
| [Memperbarui](panduan/pembaruan.md) | Pembaruan dengan `pos-deploy` dan kembali ke versi sebelumnya |
| [Cadangan dan pemulihan](panduan/cadangan-pemulihan.md) | Jadwal cadangan, bucket, latihan pemulihan, dan pindah ke VPS baru |
| [Mengatasi masalah](panduan/masalah.md) | HTTPS, lisensi, cadangan, dan paket diagnosis |

## Dukungan

Surel ke dukungan@slorog.id. Sertakan paket diagnosis dari `sudo pos-diag` (panduan [masalah](panduan/masalah.md)). Jangan pernah mengirim `/etc/pos/secrets.json`.

Celah keamanan dilaporkan secara pribadi menurut [SECURITY.md](SECURITY.md).
