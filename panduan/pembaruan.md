# Memperbarui Slorog Mandiri

Versi baru tampil di back-office, Pengaturan › Lisensi.

## Memperbarui

```
sudo pos-deploy vX.Y.Z
```

`pos-deploy` menjalankan langkah berikut:

1. memeriksa tanda tangan image dan kesehatan cadangan;
2. membuat titik pemulihan, lalu menjalankan migrasi;
3. menyalakan layanan versi baru;
4. menguji layanan lewat HTTPS.

Bila salah satu langkah gagal, `pos-deploy` kembali sendiri ke versi sebelumnya. Log setiap pembaruan ada di `/var/log/pos/pos-deploy-*.log`.

Kasir tetap menjual selama pembaruan dan mengirim antreannya begitu server menjawab lagi.

## Perintah lain

- Kembali ke versi sebelumnya: `sudo pos-deploy --rollback`.
- Versi yang berjalan: `sudo pos-deploy --status`.

`pos-install` hanya dipakai untuk memasang dan memulihkan. Unduh versi yang sama dengan rilis yang berjalan.
