# Mengatasi masalah

## HTTPS belum terbit

Pemasang berhenti di langkah 8 bila Caddy belum mendapat sertifikat Let's Encrypt.

1. Pastikan kedua record A menunjuk ke IP publik server ini, seperti tertera di konsol penyedia:

   ```
   getent hosts pos.perusahaan.co.id api.pos.perusahaan.co.id
   ```

2. Pastikan port 80 dan 443 terbuka di firewall penyedia (security group), tidak hanya di ufw.
3. Baca log penerapan terakhir di `/var/log/pos/pos-deploy-*.log` dan log Caddy: `sudo docker logs --tail 50 pos-caddy-1`.
4. Jalankan perintah `pos-install` yang sama lagi. Let's Encrypt membatasi percobaan yang gagal, jadi perbaiki dulu sebabnya.

## Lisensi tidak berlaku

Buka Pengaturan › Lisensi di back-office. Keadaannya juga tercetak di baris lisensi `ringkasan.txt` dari `sudo pos-diag`.

- **Berakhir:** perpanjang langganan lewat dukungan@slorog.id. Toko aktif lagi begitu perpanjangan tercatat, dengan data utuh.
- **Server lisensi tidak terjangkau:** buka koneksi keluar HTTPS ke `api.slorog.id`. Sewa terakhir tetap berlaku paling lama 14 hari.

Selama lisensi tidak berlaku, back-office tetap bisa membaca data, tetapi tidak bisa mengubahnya, dan kasir berhenti menjual.

## Kasir menampilkan "Lisensi tidak berlaku"

1. Periksa Pengaturan › Lisensi di back-office. Bila lisensinya berlaku, lanjut ke langkah 2.
2. Periksa tanggal dan jam HP kasir. Kasir menilai sewa dengan jam HP, jadi jam yang salah menghentikan penjualan.
3. Kasir meminta sewa lagi sendiri, dan layarnya tertutup begitu sewa sah diterima. Antrean penjualan di HP tetap utuh.

## Cadangan gagal

```
sudo pos-backup-check
sudo journalctl -t pos-backup --since today
```

Penyebab yang biasa: kunci bucket diganti atau dicabut, bucket penuh, atau disk server penuh (`df -h /srv`). Kunci baru dipasang menurut panduan [cadangan dan pemulihan](cadangan-pemulihan.md#menambah-atau-mengganti-bucket).

## Meminta bantuan

```
sudo pos-diag
```

Perintah ini mencetak jalur paket diagnosis, misalnya `/tmp/pos-diag-20270105T030000Z.tar.gz`. Paket itu memuat keadaan layanan, rilis, lisensi, cadangan, firewall, timer, dan log 24 jam. Sandi dan kunci sudah disamarkan, dan data toko tidak ikut. Periksa isinya, lalu kirim ke dukungan@slorog.id dengan uraian masalahnya.

Jangan pernah mengirim `/etc/pos/secrets.json`. Slorog tidak pernah memintanya.
