# Cadangan dan pemulihan

> **Tanpa `secrets.json`, cadangan tidak bisa dibuka.** Cadangan dienkripsi AES-256 di server sebelum dikirim, dengan sandi yang hanya ada di `/etc/pos/secrets.json`. Simpan salinannya di luar server (panduan [pasang](pasang.md), bagian 5). Simpan salinan baru setiap kali berkas itu berubah: sesudah menambah atau mengganti bucket (di bawah) dan sesudah pembaruan yang membuat kunci segel (panduan [pembaruan](pembaruan.md), Kunci segel). Server pengganti yang dipulihkan dengan salinan tanpa kunci segel tidak dapat membuka nomor HP pelanggan, rahasia TOTP, dan kunci penyedia QRIS.

## Jadwal

Cadangan berjalan sendiri lewat timer systemd:

- cadangan penuh tiap minggu dan diferensial tiap hari;
- WAL dikirim terus-menerus, paling lambat semenit sekali bila ada transaksi;
- pemeriksaan cadangan tiap jam dan pemeliharaan basis data tiap hari.

Cadangan disimpan di `/srv/pgrepo` dan, bila diisi, di bucket S3. Periksa keadaannya dengan:

```
sudo pos-backup-check
```

## Menambah atau mengganti bucket

Jalankan perintah `pos-install` yang dulu dipakai, ditambah opsi bucket:

```
sudo ./pos-install --versi vX.Y.Z --domain pos.perusahaan.co.id --email it@perusahaan.co.id \
     --s3-endpoint s3.contoh-penyedia.com --s3-region us-east-1 --s3-bucket nama-bucket \
     --s3-kredensial-file /root/s3-kredensial --ya
```

Basis data dinyalakan ulang sebentar, lalu bucket mendapat cadangan penuh pertamanya. Kunci akses bisa diganti dengan cara yang sama. Sesudahnya, simpan lagi salinan `secrets.json` yang baru.

## Latihan pemulihan

Latihan ini memulihkan cadangan penuh terakhir ke salinan sementara, memeriksanya, lalu menghapus salinan itu. Layanan tetap berjalan.

```
sudo bash -c 'set -a; . /opt/pos/.env; set +a; POS_DRILL_REPO=local POS_DRILL_SECRETS=/run/pos/secrets/pgbackrest_secrets pos-restore-drill --verify-dir /opt/pos/backup/verify.d'
```

Lakukan paling sedikit sekali sebulan.

## Pemulihan ke VPS baru

Bila server hilang atau rusak, pulihkan dari bucket S3. Yang diperlukan: bucket itu, kunci aksesnya, dan salinan `secrets.json` server lama.

1. Matikan server lama bila masih menyala. Dua server dengan `secrets.json` yang sama membuat lisensinya bercabang.
2. Siapkan VPS baru seperti panduan [pasang](pasang.md), bagian 1, dan arahkan kedua record A ke IP-nya. Kasir menyimpan alamat `api.…`, jadi tidak perlu dipasangkan ulang.
3. Salin `secrets.json` server lama dan kunci bucket ke VPS baru:

   ```
   scp slorog-secrets.json pengguna@pos.perusahaan.co.id:secrets.json
   ssh pengguna@pos.perusahaan.co.id
   sudo install -D -m 0600 secrets.json /etc/pos/secrets.json && rm secrets.json
   ```

   Buat `/root/s3-kredensial` seperti panduan [pasang](pasang.md), bagian 2.
4. Unduh `pos-install` versi yang sama dengan server lama, lalu jalankan di dalam `tmux`:

   ```
   tmux new -s pulih
   sudo ./pos-install --pulihkan --versi vX.Y.Z --domain pos.perusahaan.co.id --email it@perusahaan.co.id \
        --s3-endpoint s3.contoh-penyedia.com --s3-region us-east-1 --s3-bucket nama-bucket \
        --s3-kredensial-file /root/s3-kredensial
   ```

   Tambahkan `--s3-ca /root/s3-ca.crt` bila endpoint memakai CA sendiri.
5. Pemasang memulihkan basis data, memutar ulang WAL sampai transaksi terakhir di bucket, lalu memeriksa datanya. Selama itu back-office dan kasir belum bisa masuk; kasir tetap menjual luring.
6. Pemasang lalu bertanya di terminal:
   - Bila data berumur 24 jam atau lebih, ketik `BUKA` bila memang server lama berhenti selama itu.
   - Pertanyaan kedua menanyakan apakah, sejak titik pemulihan, ada perangkat kasir dicabut, PIN direset atau diubah, pengguna dinonaktifkan atau diaktifkan, atau peran diubah. Ketik `TIDAK ADA` bila tidak satu pun. Kasir lama tersambung lagi dan mengirim ulang penjualan yang hilang.
   - Bila ada, ketik jawaban lain. Layanan tetap dibuka, tetapi kasir lama ditahan. Ulangi perubahan itu di back-office, lalu jalankan `sudo pos-restore-check --rebind`.
7. Pemasang mencetak `SELESAI`. Akun dan kata sandi sama seperti sebelumnya.

Bila pemasang berhenti di tengah jalan, jalankan perintah yang sama lagi; pemulihan dilanjutkan dari langkah terakhir. Bila pesannya meminta menghubungi dukungan, kirim keluarannya ke dukungan@slorog.id.

Lisensinya ikut pindah bersama `secrets.json`. Pemulihan kedua dalam 48 jam membuat lisensi perlu diatur ulang oleh Slorog: hubungi dukungan.
