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

## Image database

Sebagian rilis membawa image database baru, misalnya perbaikan keamanan. `pos-deploy` tidak menggantinya sendiri, karena database berhenti sekitar 30 detik saat diganti. Bila ada image baru, keluaran `pos-deploy` memuat baris seperti ini:

```
image database baru: pos-postgres 18.7-r2. Pada jam sepi (db berhenti sekitar 30 detik): sudo pos-db-image 18.7-r2
```

Jalankan perintah di baris itu pada jam sepi. `pos-db-image` memeriksa tanda tangan image dan membuat cadangan lebih dulu, lalu menyalakan ulang database. Kasir tetap menjual selama itu. Bila gagal, image lama kembali sendiri.

Server yang belum pernah menampilkan baris itu, misalnya yang dipasang sebelum `pos-db-image` ada, cukup menjalankan perintah ini sekali pada jam sepi, sesudah memperbarui. Bila database sudah memakai image rilis yang terpasang, perintah ini tidak mengubah apa pun.

```
sudo pos-db-image $(cat /opt/pos/backup/VERSION)
```

## Perintah lain

- Kembali ke versi sebelumnya: `sudo pos-deploy --rollback`. Dari rc.38 ke rc.37 atau lebih lama, posting atau hapus dulu draf penerimaan dan stok keluar yang barisnya memakai satuan lain (dus, renteng) di back-office, menu Stok, Dokumen: rc.37 mencatat jumlah baris itu dalam satuan dasar.
- Versi yang berjalan: `sudo pos-deploy --status`.

`pos-install` hanya dipakai untuk memasang dan memulihkan. Unduh versi yang sama dengan rilis yang berjalan.
