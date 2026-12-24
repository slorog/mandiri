# Memasang Slorog Mandiri

Panduan ini untuk tim IT yang biasa memakai Linux lewat SSH. Pemasangan memakan sekitar 30 menit, sebagian besar untuk menunggu DNS dan mengunduh image.

## 1. Siapkan server dan DNS

1. Buat VPS Ubuntu 24.04 (amd64 atau arm64) dengan RAM minimal 4 GB dan disk bebas minimal 40 GB. Masuk lewat SSH dengan kunci, sebagai pengguna yang boleh `sudo`.
2. Buka port 80 dan 443 di firewall penyedia (security group). Pemasang mengatur ufw di server sendiri: masuk hanya SSH, 80, dan 443.
3. Buat dua record A ke IP server, misalnya:
   - `pos.perusahaan.co.id`: back-office;
   - `api.pos.perusahaan.co.id`: kasir.

   Pakai subdomain khusus seperti `pos.…`, bukan domain utama perusahaan. Back-office meminta peramban memakai HTTPS selama 6 bulan untuk alamatnya dan semua subdomain di bawahnya (HSTS), jadi layanan lain di bawah alamat itu yang masih HTTP tidak akan terbuka di peramban tersebut.

   Bila DNS Anda di Cloudflare, pilih **DNS only** (awan abu-abu) untuk kedua record. Pemasang mengurus HTTPS sendiri.
4. Tunggu sampai keduanya terbaca dari server:

   ```
   getent hosts pos.perusahaan.co.id api.pos.perusahaan.co.id
   ```

## 2. Siapkan bucket cadangan (disarankan)

Tanpa bucket, cadangan hanya ada di disk server. Bila server hilang, data toko ikut hilang.

1. Buat bucket S3 khusus Slorog di penyedia mana pun yang mendukung S3, dan kunci akses yang hanya boleh membaca dan menulis bucket itu.
2. Simpan kuncinya di server:

   ```
   sudo install -m 0600 /dev/null /root/s3-kredensial
   sudo nano /root/s3-kredensial
   ```

   Isinya dua baris:

   ```
   S3_KEY=kunci-akses
   S3_SECRET=kunci-rahasia
   ```

3. Bila endpoint S3 Anda memakai CA sendiri (misalnya MinIO di kantor), salin sertifikat CA-nya ke server, misalnya `/root/s3-ca.crt`.

## 3. Unduh pemasang dan siapkan kode lisensi

Unduh `pos-install` menurut [README](../README.md#mengunduh-pemasang). Kode lisensi berbentuk `SLRG-XXXXX-XXXXX-XXXXX-XXXXX` dikirim Slorog. APK kasir diunduh menurut [README](../README.md#aplikasi-kasir).

## 4. Jalankan pemasang

Jalankan di dalam `tmux` supaya pemasangan tidak terputus bila SSH putus:

```
tmux new -s slorog
sudo ./pos-install --versi v0.1.0-rc.39 --domain pos.perusahaan.co.id --email it@perusahaan.co.id \
     --kode SLRG-XXXXX-XXXXX-XXXXX-XXXXX --organisasi "Nama Usaha" --nama-pemilik "Nama Pemilik" \
     --s3-endpoint s3.contoh-penyedia.com --s3-region us-east-1 --s3-bucket nama-bucket \
     --s3-kredensial-file /root/s3-kredensial
```

- `--email` adalah akun pemilik di back-office dan alamat untuk Let's Encrypt.
- Pemasang meminta kata sandi pemilik dua kali di terminal. Simpan di pengelola sandi: back-office memintanya lagi untuk tindakan penting, misalnya membuat QR kasir.
- Endpoint dengan CA sendiri: tambahkan `--s3-ca /root/s3-ca.crt`.
- Tanpa bucket: ganti keempat opsi `--s3-…` dengan `--tanpa-cadangan-luar`.

Bila pemasang berhenti dengan pesan GAGAL, baca pesannya, perbaiki sebabnya, lalu jalankan perintah yang sama lagi. Langkah yang sudah selesai tidak diulang.

## 5. Sesudah selesai

Pemasang mencetak keadaan lisensi, lalu `SELESAI` beserta alamat back-office.

1. **Simpan `secrets.json` di luar server.** Tanpa berkas itu cadangan tidak bisa dibuka, juga oleh Slorog. Di server:

   ```
   sudo install -m 0600 -o "$USER" /etc/pos/secrets.json ~/secrets.json
   ```

   Dari laptop, unduh lalu hapus salinan di server:

   ```
   scp pengguna@pos.perusahaan.co.id:secrets.json slorog-secrets.json
   ssh pengguna@pos.perusahaan.co.id rm secrets.json
   ```

   Simpan `slorog-secrets.json` di pengelola sandi atau penyimpanan terenkripsi, tidak di bucket cadangan.
2. **Masuk back-office** di `https://pos.perusahaan.co.id` dengan surel dan kata sandi pemilik.
3. **Tambahkan kasir dan produk.** Kasir masuk ke aplikasi dengan PIN. Di Tim dan perangkat › Staf › **Tambah staf**, isi nama, peran Kasir, outlet, dan PIN kasir 6–12 digit tanpa urutan atau angka berulang. Lalu di Katalog › Produk › **Tambah produk**, tambahkan setidaknya satu produk.
4. **Pasang kasir.** Pasang APK menurut [README](../README.md#aplikasi-kasir). Di back-office buka Tim dan perangkat › Perangkat, buka **Aktifkan kasir dengan QR dari back-office**, pilih outlet, lalu **Buat kode pasangan**. Back-office meminta kata sandi Anda lagi. Di aplikasi pilih **Pindai QR aktivasi** dan arahkan kameranya ke QR itu. Kasir menampilkan alamat lengkap server dari QR, misalnya `https://api.pos.perusahaan.co.id`, dan memintanya dipastikan. Bila alamat itu server Anda, ketuk **Pasangkan ke server ini**; bila bukan, ketuk **Batal**. Jangan pilih **Pasangkan dengan kode di layar**: cara itu untuk toko yang memakai server Slorog.
5. **Jual satu transaksi.** Di HP pilih kasir, ketik PIN-nya, buka shift, lalu jual. Penjualan tampil di Dasbor back-office begitu HP tersinkron.
6. **Periksa lisensi** di Pengaturan › Lisensi: keadaan, tanggal berakhir, jumlah outlet, dan versi terbaru.
