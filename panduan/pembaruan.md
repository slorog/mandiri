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

## Layanan lain di bawah alamat back-office

Mulai rc.39, back-office meminta peramban memakai HTTPS selama 6 bulan untuk alamatnya dan semua subdomain di bawahnya (HSTS). Sebelumnya hanya untuk alamat itu sendiri. Bila layanan lain di bawah alamat back-office atau API masih memakai HTTP, pindahkan ke HTTPS atau ke alamat lain sebelum memperbarui. Sesudahnya, layanan itu tidak akan terbuka di peramban yang pernah membuka back-office.

## Kunci segel

Server menyegel nomor HP, alamat, dan catatan pelanggan, rahasia TOTP, dan kunci API penyedia QRIS dengan kunci segel (`seal_key`) di `/etc/pos/secrets.json`. Server yang dipasang sebelum kunci segel ada mendapatkannya pada pembaruan pertama yang mengenalnya, dan keluaran `pos-deploy` memuat baris ini:

```
kunci segel dibuat dan disimpan di /etc/pos/secrets.json: simpan lagi salinan berkas itu di luar server ini, menggantikan salinan lama
```

Sesudah baris itu muncul, simpan lagi salinan `secrets.json` di luar server dengan cara di panduan [pasang](pasang.md), bagian 5, lalu hapus salinan lama. Server pengganti yang dipulihkan dengan salinan lama tidak dapat membuka nomor pelanggan, rahasia TOTP, dan kunci penyedia QRIS yang disegel kunci itu.

Rahasia TOTP dan kunci penyedia QRIS yang disimpan sebelum pembaruan itu disegel ulang dengan kunci segel pada pembaruan berikutnya, dengan baris `segel ulang: resealed: …` di keluaran `pos-deploy`. Penundaan ini menjaga `pos-deploy --rollback` ke versi sebelum kunci segel tetap dapat membuka rahasia lama.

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

- Kembali ke versi sebelumnya: `sudo pos-deploy --rollback`. Baca dulu batasnya:
  - **Jangan kembali dari rc.39 ke rc.38 sesudah aplikasi kasir rc.39 terpasang di HP kasir.** rc.38 belum mengenal retur dan uang muka, jadi server menahannya sampai maju lagi. Shift yang ditutup sementara itu menyimpan perkiraan kas tanpa retur tunai dan uang muka tunainya, dan selisihnya tetap keliru sesudah server maju. Perbarui ke versi berikutnya, atau hubungi dukungan@slorog.id.
  - Dari rc.38 ke rc.37 atau lebih lama, posting atau hapus dulu draf penerimaan dan stok keluar yang barisnya memakai satuan lain (dus, renteng) di back-office, menu Stok, Dokumen: rc.37 mencatat jumlah baris itu dalam satuan dasar.
  - Versi sebelum kunci segel tidak dapat membuka rahasia TOTP dan kunci penyedia QRIS yang disimpan sesudah pembaruan yang membuat kunci itu. Sesudah kembali ke sana, TOTP tersebut perlu direset dan kredensial QRIS dimasukkan ulang. Hubungi dukungan@slorog.id bila perlu.
- Versi yang berjalan: `sudo pos-deploy --status`.

`pos-install` hanya dipakai untuk memasang dan memulihkan. Unduh versi yang sama dengan rilis yang berjalan.
