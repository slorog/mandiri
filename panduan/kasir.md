# Panduan harian kasir

Panduan ini untuk kasir di toko yang memakai Slorog Mandiri. Isinya kerja harian di aplikasi kasir, dari masuk sampai tutup shift. Bacanya sekitar 10 menit.

Tulisan **tebal** adalah tulisan yang tampil di layar.

## 1. Sebelum mulai

Pengelola memasang aplikasi kasir dan memasangkan HP ke server toko menurut [panduan pemasangan](pasang.md#5-sesudah-selesai). Bila layar menampilkan **Pasangkan perangkat**, HP ini belum dipasangkan. Panggil pengelola. Di Slorog Mandiri, HP dipasangkan hanya lewat **Pindai QR aktivasi**.

### Masuk dengan PIN

1. Di layar **Pilih operator**, ketuk nama Anda. Bila layar langsung meminta PIN atas nama orang lain, ketuk **Ganti operator**.
2. Ketik PIN Anda, 6–12 angka. Bila Anda pernah masuk di HP ini, aplikasi masuk sendiri begitu angka terakhir diketik. Bila belum, ketuk **Masuk**.

Masuk pertama kali di sebuah HP perlu internet. Tanpa internet, layar menulis **Masuk pertama di perangkat ini perlu internet.**

Nama Anda tidak ada? Minta pemilik menambahkan Anda sebagai staf di outlet ini, lalu sambungkan HP ke internet. Daftar nama datang dari server.

### Bila PIN salah

- Setiap PIN salah: **PIN tidak cocok. Coba lagi.**
- Sesudah 5 kali salah berturut-turut: **Terlalu banyak PIN salah. Coba lagi dalam …** Waktu tunggunya mulai 30 detik dan makin lama setiap kali salah lagi, sampai 1 jam. Layar menulisnya dalam detik, menit, atau jam dan menit.
- Sesudah 10 kali salah: **PIN terkunci. Minta manajer mengatur ulang.**
- Bila PIN salah 30 kali dalam 10 menit di satu HP, oleh siapa pun, HP itu terkunci untuk semua kasir. Kunci pertama berlaku 15 menit. Bila terulang sebelum ada yang berhasil masuk, setiap kunci dua kali lebih lama dari yang sebelumnya, paling lama 1 hari. Selama HP tersambung internet, layar menulis **Terlalu banyak PIN salah. Coba lagi dalam …** dengan sisa waktunya, misalnya 24 jam 0 menit. Tanpa internet, layar menulis **Perangkat terkunci karena terlalu banyak PIN salah. Sambungkan perangkat ke internet, lalu masuk lagi; bila masih terkunci, waktu tunggunya akan tampil.** Lakukan seperti pesannya.

### Lupa PIN

Layar PIN menulis **Lupa PIN? Minta manajer**.

1. Minta pemilik atau manajer mengatur ulang PIN Anda di back-office. Mereka mendapat kode sementara 6 angka untuk Anda.
2. Sambungkan HP ke internet.
3. Ketuk nama Anda, lalu ketik kode itu seperti PIN. Ketuk **Masuk** bila aplikasi belum masuk sendiri.
4. Layar menulis **Kode sementara benar. Buat PIN baru 6–12 digit yang hanya Anda ketahui.**
5. Ketik PIN baru, ketuk **Lanjut**, ketik sekali lagi, lalu ketuk **Simpan**.

PIN yang mudah ditebak, seperti urutan atau angka berulang, ditolak.

### Layar kasir

Sesudah shift dibuka, menu tampil di bawah layar, atau di kiri pada tablet lebar: **Jual**, **Tertahan**, **Transaksi**, **Shift** (di tablet: **Shift dan kas**), dan **Lainnya**. Outlet yang punya mesin laundry koin juga menampilkan **Mesin** sesudah **Jual**, atau di dalam **Lainnya** bila outlet itu memakai menu **Meja**.

Di kanan atas ada tanda sinkron (lihat [bagian 11](#11-saat-internet-putus)) dan kotak berisi inisial nama Anda.

Bila layar tidak disentuh 2 menit, aplikasi terkunci sendiri. Isi keranjang tetap ada. Masuk lagi dengan PIN.

## 2. Buka shift

Satu HP hanya punya satu shift terbuka. Bila belum ada, layar menampilkan **Mulai shift**.

1. Bila tampil **Kas akhir shift lalu**, cocokkan dengan uang di laci.
2. Hitung uang di laci, lalu isi **Kas awal**. Kolom itu sudah terisi; angka pertama yang Anda ketik menggantinya.
3. Ketuk **Mulai shift**. Aplikasi pindah ke **Jual**.

## 3. Menjual

### Memilih produk

- Ketuk produk untuk memasukkannya ke keranjang. Setiap ketukan menambah satu.
- Cari lewat kolom **Cari produk atau kode**: ketik nama, kode, atau barcode.
- Ketuk kategori di atas daftar untuk menyaring. **Sering** berisi produk yang paling sering terjual di kasir ini selama 7 hari terakhir.
- Setiap varian punya kartu sendiri, bernama produk dan variannya.
- Untuk produk berharga bebas, aplikasi meminta **Harga satuan**. Ketik harganya, lalu ketuk **Tambah ke keranjang**.
- Untuk produk yang jumlahnya boleh pecahan, aplikasi meminta **Jumlah**. Ketik dengan koma, misalnya 0,25, lalu ketuk **Tambah ke keranjang**.
- Untuk produk per m², misalnya karpet, isi **Panjang** dan **Lebar** dalam meter. Aplikasi menghitung luasnya.
- Bila produk punya minimum, misalnya 3 kg, jumlah yang kurang ditagih sebesar minimumnya. Keranjang dan struk tetap menyebut ukuran sebenarnya, misalnya **1,8 kg, minimum 3 kg**.
- Kartu produk bisa menulis **Sisa …** atau **Habis**. Produk yang **Habis** tetap bisa dijual.

### Memindai barcode

- Dengan kamera: ketuk tombol kamera di samping kolom cari, lalu arahkan ke barcode. Setiap barcode yang terbaca masuk ke keranjang dan HP bergetar. Ketuk **Selesai** bila sudah.
- Dengan pemindai USB atau Bluetooth: ketuk tombol pemindai di samping kolom cari. Kolom menulis **Pindai barcode sekarang**. Pindai barangnya. Untuk mengetik lagi, ketuk kolom cari.
- Barcode dus atau satuan lain masuk ke keranjang sebagai satu satuan itu, misalnya **1 dus**, dengan harga dusnya.
- Barcode yang tidak dikenal: **Barcode … tidak ada di katalog.** Cari produknya dengan nama.

### Memilih mesin

Bagian ini untuk outlet laundry koin. Saat Anda mengetuk atau memindai produk yang dijalankan di mesin, misalnya Cuci 10 kg, aplikasi menampilkan **Pilih mesin**.

1. Ketuk mesin yang **Kosong**. Produknya masuk ke keranjang bersama nama mesinnya.
2. Terima pembayarannya seperti biasa. Mesin dihitung berjalan sejak transaksinya selesai, dan struk menyebut, misalnya, **Cuci 1, sampai 10:45**.
3. Nyalakan mesinnya. Aplikasi tidak tersambung ke mesin, jadi yang tampil adalah waktu yang dibeli pelanggan.

Mesin yang bertanda **Berjalan sampai …** atau **Di keranjang** tetap bisa dipilih, misalnya untuk antrean berikutnya atau untuk menambah waktu pengering. Aplikasi menyebut kapan giliran itu mulai dan selesai. Bila pelanggan setuju, ketuk **Tetap pilih …**.

Buka menu **Mesin** untuk melihat mesin mana yang kosong dan mana yang berjalan sampai jam berapa.

- Salah pilih mesin: hapus barisnya dari keranjang, tambahkan lagi produknya, lalu pilih mesin yang benar.
- Dua mesin sekaligus: tambahkan produknya dua kali dan pilih mesin yang berbeda. Jumlah 2 di satu mesin berarti dua giliran berurutan.
- Pesanan yang masih ditahan belum menjalankan mesinnya.
- Outlet yang juga memakai Mode jasa: bayar giliran mesin tanpa memilih pelanggan, supaya tidak menjadi tiket di **Papan**.
- Saat internet putus, menu **Mesin** hanya memuat data terakhir dan penjualan di HP ini. Lihat dulu mesinnya sebelum memilih yang tampak kosong.

### Memilih petugas

Bagian ini untuk toko yang memberi komisi kepada orang yang mengerjakan, misalnya salon. Saat Anda menambahkan barang berkomisi yang pertama ke keranjang, aplikasi menampilkan **Pilih petugas**.

1. Ketuk nama orang yang mengerjakannya. Bila tidak ada, ketuk **Tanpa petugas**.
2. Lanjutkan menambah barang. Barang berkomisi berikutnya mengikuti petugas di baris berkomisi yang terakhir, tanpa bertanya lagi.
3. Untuk menggantinya, ketuk nama petugas di baris barangnya, lalu pilih nama yang benar.

- Dua potong rambut dalam satu pembayaran, dikerjakan dua orang: ketuk nama petugas di barisnya, pilih **1 saja**, lalu pilih orang keduanya. Barangnya menjadi dua baris.
- Bila **Pilih petugas** ditutup tanpa memilih, barangnya tidak masuk ke keranjang.
- Struk tidak menyebut nama petugas.
- Petugas tiket jasa bisa dipilih saat tiketnya diterima, dan diganti saat tiketnya dibuka untuk dibayar. Sesudah dibayar, hanya pemilik atau admin yang bisa menggantinya, di back-office.

### Keranjang

- Di HP, ketuk **Keranjang · … barang** untuk membuka atau menutup keranjang. Di tablet, keranjang selalu tampil di kanan.
- Ubah jumlah dengan tombol plus dan minus. Pada jumlah 1, tombol minus menjadi tempat sampah untuk menghapus barang itu. Menggeser barang ke samping juga menghapusnya. Salah hapus? Ketuk **Urungkan**.
- Barang yang punya satuan lain menampilkan satuannya di barisnya, misalnya **pcs**. Ketuk satuan itu untuk membuka **Pilih satuan**, lalu pilih satuan lain, misalnya dus (isi 40 pcs). Jumlah barisnya tetap, jadi 3 pcs menjadi 3 dus.
- Harga grosir dipakai otomatis. Begitu jumlah satu barang di keranjang mencapai batas grosirnya, dihitung bersama isi dus yang ikut dibeli, barang itu yang dijual per pcs memakai harga grosir. Dus tetap seharga dusnya. Contoh: mi instan Rp3.500 per pcs, dus isi 40 Rp120.000, grosir mulai 12 pcs Rp3.200. 12 pcs menjadi Rp38.400, dan 1 dus dengan 3 pcs menjadi Rp129.600.
- Untuk mengosongkan keranjang, ketuk **Kosongkan keranjang** (di tablet: ikon keranjang dicoret). Pilih alasannya, misalnya **Pelanggan pergi** atau **Salah pilih**, lalu ketuk **Kosongkan keranjang** sekali lagi.

Di setiap daftar alasan, **Lainnya** wajib diberi catatan.

### Diskon

1. Untuk satu barang, ketuk nama barang di keranjang. Untuk seluruh pesanan, ketuk **Diskon pesanan**.
2. Pilih **%** atau **Rp**, lalu isi **Besar diskon**.
3. Pilih alasannya, misalnya **Pelanggan setia**.
4. Ketuk **Pakai diskon**. Untuk membuang diskon, buka lagi lalu ketuk **Hapus diskon**.

Kasir boleh memberi diskon sampai Rp50.000 per pesanan, asal tidak lebih dari 10% pesanan. Di atas itu, keranjang menulis **Diskon melewati batas kasir: perlu persetujuan saat Bayar.** Atasan menyetujuinya saat Anda mengetuk **Bayar** (lihat [bagian 6](#6-persetujuan-atasan)). Persetujuan itu berlaku 30 menit.

### Menahan pesanan

Tahan pesanan yang belum dibayar, misalnya pesanan meja, supaya Anda bisa melayani pelanggan lain.

1. Buka keranjang, lalu ketuk **Tahan** (di tablet: ikon jeda).
2. Aplikasi memberi nama otomatis, misalnya T-01. Isi **Nama pemesan (opsional)** bila perlu.
3. Ketuk **Tahan pesanan**. Layar menulis **Pesanan T-01 ditahan**.

Bila Anda menekan tombol kembali saat keranjang berisi, aplikasi bertanya **Simpan sebagai pesanan tertahan?**

Untuk melanjutkan, buka **Tertahan**. Angka pada menu itu adalah jumlah pesanan yang ditahan. Ketuk pesanannya, dan pesanan terbuka di **Jual**. Bila keranjang sedang berisi, isinya ditahan dulu sebagai pesanan sendiri.

- Menghapus pesanan tertahan: ketuk ikon tempat sampah, pilih alasannya, lalu ketuk **Hapus pesanan**.
- Pesanan dari hari sebelumnya ada di bawah **Hari bisnis lalu** dan bertanda **Basi**.
- **Gabung pesanan** menyatukan beberapa pesanan tertahan ke pesanan yang paling dulu ditahan.
- **Pisah tagihan** di keranjang memisahkan barang yang dibayar sekarang. Sisanya ditahan dan bisa dibuka lagi dari **Tertahan**.

### Uang muka (DP)

Pelanggan boleh membayar sebagian dulu untuk pesanan yang ditahan, sekali atau beberapa kali. Uangnya masuk ke laci shift yang sedang terbuka, tetapi belum dihitung sebagai penjualan sampai pesanannya dilunasi.

1. Saat menahan pesanan, ketuk **Tahan dan terima uang muka**. Untuk pesanan yang sudah ditahan, buka pesanannya dari **Tertahan**, lalu ketuk **Terima uang muka**.
2. Pilih cara bayarnya dan isi **Jumlah uang muka**. Paling banyak sebesar sisa tagihannya. Untuk tunai, isi **Uang diterima** bila pelanggan memberi uang lebih.
3. Ketuk **Terima uang muka** (nontunai: **Konfirmasi pembayaran diterima**). Layar menulis, misalnya, **Uang muka Rp20.000 untuk A-07 diterima**, dan nota ambil yang tercetak menyebut setiap uang muka serta **Sisa** yang harus dibayar.

Di **Tertahan**, pesanan itu bertanda, misalnya, **DP Rp20.000, sisa Rp30.000**. Saat pelanggan melunasi, buka pesanannya dan ketuk **Bayar**: aplikasi hanya menagih sisanya. Satu pesanan memegang paling banyak 8 uang muka. Total pesanan tidak boleh kurang dari uang muka yang sudah diterima.

Pesanan yang memegang uang muka tidak bisa dihapus atau digabung. Bila pelanggan batal, kembalikan dulu uang mukanya:

1. Buka pesanannya dari **Tertahan**, lalu ketuk **Retur uang muka**. Bila ada beberapa, pilih salah satu atau **Semua**.
2. Pilih alasannya, lalu atasan menyetujui (lihat [bagian 6](#6-persetujuan-atasan)). Atasan mengetik PIN sekali untuk setiap uang muka.
3. Layar menulis **Uang muka dikembalikan**, dan slip RETUR UANG MUKA tercetak. Kembalikan uang tunainya dari laci. Uang muka nontunai dikembalikan pemilik di luar aplikasi.
4. Hapus pesanannya seperti biasa.

## 4. Bayar

Ketuk **Bayar**. Tombolnya menunjukkan total tagihan. Pilih cara bayarnya. Yang tampil hanya cara bayar yang diaktifkan pemilik.

### Tunai

1. **Uang pas** sudah terpilih. Bila pelanggan memberi uang lebih, ketuk pecahan yang sesuai atau ketik jumlahnya di **Uang diterima**.
2. **Kembalian** tampil besar. Siapkan kembaliannya dari laci.
3. Ketuk **Selesaikan**.

- Bila uangnya kurang, tombol menulis **Kurang …** dan belum bisa diketuk.
- Untuk uang yang sangat besar, aplikasi bertanya **Periksa nominal**. Ketuk **Ubah** untuk membetulkan, atau **Ya, benar** bila memang benar.
- Bila outlet membulatkan pembayaran tunai, layar menampilkan **Pembulatan tunai**.

### QRIS toko, transfer, atau kartu

Aplikasi tidak membuat kode QR. Untuk QRIS, pelanggan memindai QRIS cetak milik toko.

1. Ketuk cara bayarnya, misalnya **QRIS**, **Transfer bank**, atau **Kartu debit/kredit**.
2. Sebutkan jumlahnya, lalu tunggu pelanggan membayar.
3. Pastikan uangnya sudah masuk. Layar mengingatkan: **Pastikan pembayaran sudah masuk di mesin EDC atau aplikasi pembayaran sebelum mengonfirmasi.**
4. Isi **Nomor referensi** dari bukti bayar.
5. Ketuk **Konfirmasi pembayaran diterima**.

### Dua cara bayar

Pelanggan boleh membayar dengan dua cara, misalnya sebagian tunai dan sisanya transfer.

1. Pilih cara pertama dan isi bagiannya: tunai di **Uang diterima**, cara lain di **Jumlah dibayar** beserta nomor referensinya.
2. Ketuk **Tambah metode**.
3. Bayar **Sisa tagihan** dengan cara kedua.

Paling banyak dua cara. Tombol ✕ pada bagian yang sudah dibayar hanya untuk bagian yang uangnya sudah Anda kembalikan ke pelanggan.

### Sesudah bayar

Layar menampilkan **Pembayaran berhasil**, kembalian, dan nomor transaksi. Ketuk **Transaksi baru** untuk pelanggan berikutnya.

## 5. Struk

Aplikasi mencetak ke printer termal Bluetooth 58 mm. Bila printer sudah dipasang di aplikasi, struk tercetak sendiri sesudah bayar. Layar menulis **Mencetak struk…**, lalu **Struk tercetak.**

- **Cetak ulang** mencetak salinan bertanda SALINAN.
- Untuk transaksi yang sudah lewat, buka **Transaksi** dan ketuk transaksinya. Di halaman **Struk**, ketuk **Cetak struk** atau **Cetak ulang**.
- **Bagikan** mengirim struk sebagai gambar lewat aplikasi lain di HP.
- **WhatsApp** meminta **Nomor WhatsApp pelanggan (opsional)**. Kosongkan untuk memilih kontak di WhatsApp. Nomornya tidak disimpan.

### Bila struk tidak keluar

Penjualan tetap tersimpan. Layar menulis sebabnya, misalnya **Printer tidak terhubung. Nyalakan printer lalu ketuk Coba lagi.**

1. Nyalakan printer dan periksa kertasnya.
2. Dekatkan HP ke printer, kurang dari 1 meter.
3. Ketuk **Coba lagi**.

Bila tetap gagal, kirim struk lewat **Bagikan** atau **WhatsApp**. Di **Transaksi**, penjualan itu bertanda **Struk belum tercetak**. Pesan **Belum ada printer. Atur di Lainnya → Printer.** berarti printer belum dipasang di aplikasi. Ikuti langkah di bawah.

### Memasang printer

1. Nyalakan printer. Di HP, buka Pengaturan › Bluetooth dan pasangkan printernya. PIN printer biasanya 0000 atau 1234.
2. Di aplikasi, buka **Lainnya** › **Printer**. Ketuk **Izinkan** bila diminta.
3. Pilih printernya di **Printer Bluetooth yang sudah dipasangkan di HP ini**. Bila belum muncul, ketuk **Muat ulang**.
4. Ketuk **Uji cetak**, lalu periksa kertasnya seperti yang diminta layar.
5. Ketuk **Simpan**.

## 6. Persetujuan atasan

Empat hal perlu disetujui atasan, langsung di HP kasir ini:

- diskon di atas batas kasir;
- pembatalan transaksi;
- retur, termasuk retur uang muka;
- kas masuk atau kas keluar di atas batas kasir.

1. Layar **Persetujuan** terbuka. Atasan mengetuk namanya.
2. Atasan mengetik PIN persetujuannya. PIN ini berbeda dari PIN untuk masuk.
3. Ketuk **Setujui** bila aplikasi belum melanjutkan sendiri.

Persetujuan selalu perlu internet. Tanpa internet, layar menulis **Persetujuan perlu internet: kasir ini belum boleh menyetujui tanpa tersambung ke server. Sambungkan perangkat, lalu coba lagi.**

Siapa yang boleh menyetujui:

- Diskon: manajer sampai Rp500.000 dan 30% pesanan; pemilik dan admin berapa pun.
- Pembatalan: manajer untuk transaksi orang lain sampai Rp2.000.000; pemilik dan admin semua transaksi.
- Retur: manajer untuk retur yang diminta orang lain atas transaksi orang lain, sampai Rp500.000 untuk semua retur satu transaksi dan paling lama 7 hari sesudah transaksinya; pemilik dan admin semua retur.
- Kas masuk dan keluar: pemilik, admin, atau manajer.

Kasir tidak bisa menyetujui. Atasan menyiapkan PIN persetujuannya sekali di setiap HP, lewat **Lainnya** › **PIN persetujuan**, dengan internet dan kata sandi back-office. Menu itu hanya tampil bila yang masuk adalah atasan. Bila belum ada yang menyiapkannya, layar menulis pesan yang diawali **Belum ada penyetuju dengan PIN persetujuan di kasir ini.**

## 7. Membatalkan dan meretur transaksi

Batalkan transaksi yang salah selama shift-nya masih terbuka. Bila pelanggan mengembalikan sebagian atau semua barangnya, buat retur.

### Membatalkan

Transaksi hanya bisa dibatalkan selama shift-nya masih terbuka di HP ini. Setiap pembatalan perlu persetujuan atasan dan internet.

1. Buka **Transaksi**, lalu ketuk transaksinya.
2. Ketuk **Batalkan transaksi**, lalu baca akibatnya di layar.
3. Pilih alasannya, misalnya **Salah input item**, **Salah metode bayar**, **Harga salah**, atau **Pelanggan batal**.
4. Ketuk **Batalkan**.
5. Atasan menyetujui (lihat [bagian 6](#6-persetujuan-atasan)).
6. Layar menulis **Transaksi dibatalkan**. Kembalikan uang tunainya kepada pelanggan, lalu ketuk **Sudah dikembalikan**. Pembayaran nontunai dikembalikan di luar aplikasi.

Struknya bertanda **BATAL** dan tidak bisa dicetak atau dikirim lagi. Bila transaksi itu menjalankan mesin, gilirannya di menu **Mesin** ikut dilepas. Retur tidak melepas mesin.

Bila shift sudah ditutup, layar menulis **Transaksi ini tidak bisa dibatalkan lagi: shift-nya sudah ditutup atau transaksi sudah dibatalkan.** Buat retur bila pelanggan mengembalikan barangnya, atau laporkan ke pemilik.

### Retur

Retur mengembalikan sebagian atau semua barang dari satu transaksi, juga sesudah shift-nya ditutup. Retur hanya bisa dibuat untuk transaksi dari HP ini dan saat ada shift yang terbuka. Uang tunainya keluar dari laci shift yang sedang terbuka. Setiap retur perlu persetujuan atasan dan internet.

1. Buka **Transaksi**, lalu ketuk transaksinya.
2. Ketuk **Retur**. Bila transaksi sudah tidak bisa dibatalkan, tersedia juga **Retur penuh**, yang langsung memilih semua barang yang tersisa.
3. Atur jumlah setiap barang yang dikembalikan. Batasnya tertulis di bawah nama barang: **Sisa dapat diretur**. Bila barangnya dikerjakan petugas, namanya juga tertulis di situ. Pilih baris petugas yang benar, karena komisinya ikut dikurangi. Di HP, ketuk **Lanjut**.
4. Pilih alasannya, misalnya **Barang rusak**, **Salah pesan pelanggan**, atau **Salah input kasir**. Untuk **Lainnya**, tulis catatannya.
5. Periksa **Kembali ke stok**. Pilihan ini terisi sendiri dari alasannya dan bisa diubah. Matikan bila barangnya tidak bisa dijual lagi.
6. Periksa uang yang dikembalikan di baris **Dikembalikan**, lalu ketuk **Konfirmasi retur**.
7. Atasan menyetujui (lihat [bagian 6](#6-persetujuan-atasan)).
8. Layar menulis **Retur tersimpan**. Kembalikan uang tunainya kepada pelanggan, lalu ketuk **Sudah dikembalikan**. Pembayaran nontunai, misalnya QRIS, dikembalikan pemilik lewat penyedia pembayarannya, di luar aplikasi.

Struk retur tercetak sendiri. Untuk mencetaknya lagi, ketuk ikon printer di samping nomor retur pada transaksinya; cetakan ulang bertanda SALINAN. Di **Transaksi**, transaksi itu bertanda **RETUR SEBAGIAN**, atau **DIRETUR** bila semua barangnya sudah kembali.

## 8. Dapur dan bar

Bagian ini hanya berlaku bila pemilik menyalakan Mode F&B di back-office. Sesudah itu, sambungkan HP ke internet agar pengaturannya sampai.

- Tiket tercetak saat pesanan ditahan dengan **Tahan** dan saat pesanan dibayar, hanya untuk barang yang belum pernah tercetak di tiket.
- Judul tiket adalah DAPUR atau BAR dengan nama pesanan, misalnya DAPUR T-01. Pesanan yang langsung dibayar tanpa ditahan berjudul LANGSUNG.
- Tiket untuk barang yang ditambahkan kemudian bertanda TAMBAHAN.
- Pemilik mengatur rute tiap kategori: dapur, bar, atau tanpa tiket. Barang tanpa kategori masuk ke dapur.
- Pasang printernya di **Lainnya** › **Printer dapur** dan **Printer bar**, dengan cara yang sama seperti printer struk. Tanpa printer bar, tiket bar tercetak di printer dapur.

Bila ada tiket yang belum tercetak, ikon dapur dengan angka tampil di atas layar. Ketuk ikonnya:

- **Menunggu printer**: tiket tercetak sendiri begitu printer siap.
- **Gagal dicetak**: ketuk **Cetak lagi**.

## 9. Meja dan pelayan

Bagian ini hanya berlaku bila pemilik menyalakan Layanan meja di back-office. Menu **Meja** lalu menampilkan setiap meja per area dengan statusnya: **Kosong**, **Terisi**, atau **Tagihan dicetak**. Ketuk meja kosong untuk mencatat pesanan di meja itu. Ketuk meja terisi untuk membuka pesanannya.

### Mencatat pesanan meja

1. Pilih produk seperti biasa.
2. Ketuk **Tahan**, atau **Kirim pesanan** bila Anda pelayan. Pilih mejanya, atau **Tanpa meja**.
3. Bila Mode F&B menyala, tiket dapur tercetak dengan nomor pesanan dan mejanya, misalnya DAPUR - A-07 - Meja Dalam 1. Barang yang ditambahkan kemudian tercetak di tiket bertanda TAMBAHAN.

Untuk memindahkan pesanan, buka pesanannya, ketuk **Pindah meja**, lalu pilih meja baru. Meja yang sudah terisi boleh dipilih setelah Anda mengonfirmasi.

### Mode pelayan

Pelayan masuk dengan PIN seperti kasir, tanpa membuka shift. Pelayan mencatat dan mengirim pesanan, memindahkan meja, dan mencetak tagihan, tetapi tidak menerima bayaran.

- Saat tamu siap membayar, buka pesanannya, ketuk **Serahkan ke kasir**, lalu pilih HP kasir. Layar menulis **Pesanan … diserahkan ke …**, dan pesanan pindah ke HP kasir. Langkah ini butuh internet.
- Selama internet mati, pesanan belum bisa diserahkan. Agar dibayar saat itu juga, minta kasir masuk di HP Anda lewat **Ganti operator**. Kasir membuka shift di HP Anda dan menutupnya setelah internet kembali.

### Tagihan dan bayar

1. Buka pesanan dari **Meja** atau **Tertahan**, lalu ketuk **Cetak tagihan**. Tagihan tercetak di printer struk HP ini, dan meja berstatus **Tagihan dicetak**.
2. Ketuk **Bayar** seperti biasa. Untuk membayar sebagian, pakai **Pisah tagihan** (lihat [Menahan pesanan](#menahan-pesanan)).
3. Setelah semua bagian dibayar, meja kembali **Kosong**.

Pesanan dari HP lain tampil paling lambat 30 detik selama internet menyala. Saat luring, layar Meja menulis **Luring · data meja per …**, dan meja yang tampak kosong tetap bisa dipakai.

## 10. Tiket jasa (laundry, salon, servis)

Bagian ini hanya berlaku bila pemilik menyalakan Mode jasa di back-office. Pesanan yang ditahan lalu menjadi tiket bernomor, misalnya A-127, dengan pelanggan, janji selesai, dan status. Menu **Tertahan** berganti menjadi **Papan**.

### Menerima tiket

1. Pilih layanannya dan isi beratnya atau jumlahnya, misalnya 6,25 kg.
2. Ketuk **Tahan**, lalu **Pelanggan**. Cari dengan nama atau 4 digit akhir nomor HP-nya. Bila belum terdaftar, ketuk **Pelanggan baru**, isi nomor HP dan namanya, tambahkan alamatnya bila pesanannya diantar, bacakan persetujuannya, centang yang disetujui pelanggan, lalu ketuk **Simpan dan pakai**.
3. Periksa **Janji selesai**. Aplikasi mengisinya dari lama pengerjaan layanan yang paling lama. Bila perlu, pilih waktu lain.
4. Ketuk **Tahan pesanan**, atau **Tahan dan terima uang muka** bila pelanggan membayar sebagian dulu (lihat [Uang muka](#uang-muka-dp)).

Nota ambil berisi nomor tiket, janji selesai, sisa yang harus dibayar, dan kode QR tercetak. Berikan kepada pelanggan untuk dibawa saat mengambil.

Pelanggan yang membayar penuh di depan: ketuk **Bayar**, pilih **Pelanggan**, lalu selesaikan pembayarannya. Nota ambilnya bertulisan LUNAS. Pembayaran tanpa pelanggan tidak menjadi tiket.

### Papan

**Papan** menampilkan tiket yang masih terbuka per status, dengan janji terdekat di atas. Tiket yang melewati janjinya bertulisan, misalnya, **Lewat 3 jam**.

- **Mencari tiket**: ketik nomor tiket, nama, atau 4 digit akhir nomor HP.
- **Mengubah status**: ketuk tiketnya, lalu pilih statusnya di bawah **Ubah status**, misalnya **Dikerjakan** atau **Siap**.
- **Mencetak nota lagi**: ketuk tiketnya, lalu **Cetak nota ambil**.

Tiket dari HP lain tampil paling lambat 30 detik selama internet menyala. Untuk mengubah atau membayar tiket yang dipegang HP lain, buka tiketnya, lalu ketuk **Ambil alih**. Langkah ini butuh internet.

### Mengabari pelanggan lewat WhatsApp

Buka tiketnya dari **Papan**. Ketuk **Kirim nota lewat WA** saat menerima tiket, atau **Kabari lewat WA** begitu tiketnya **Siap**. WhatsApp terbuka ke nomor pelanggan dengan pesan yang sudah terisi: total, uang muka, dan sisanya. Periksa pesannya, lalu kirim dari WhatsApp.

- Nomor lengkapnya diminta ke server saat itu juga, dan tidak disimpan di HP kasir. Bila internet putus, pilih sendiri kontak pelanggan di WhatsApp.
- Aplikasi tidak tahu apakah pesannya jadi Anda kirim, jadi tiket tidak bertanda sudah dikabari.

### Saat pelanggan mengambil

1. Di **Papan**, ketuk **Pindai nota ambil**, lalu arahkan kamera ke QR di nota. Bila notanya hilang, cari dengan nama atau 4 digit akhir nomor HP. Cocokkan nama dan 4 digit di tiketnya dengan orang yang mengambil.
2. Bila belum lunas, ketuk **Buka**, lalu **Bayar**. Aplikasi hanya menagih sisanya. Sesudah pembayaran berhasil, ketuk **Tandai Diambil**.
3. Bila sudah lunas, langsung ketuk **Tandai Diambil**.

Tiket yang lunas dan sudah diambil hilang dari Papan. Tiket yang diambil sebelum dibayar tetap tampil di kolom **Diambil, belum bayar** sampai dilunasi. Tiket yang sudah lunas tetapi masih menahan uang muka tampil di kolom **Diambil, DP belum kembali** sampai uangnya Anda kembalikan lewat **Retur uang muka**.

## 11. Saat internet putus

Anda tetap bisa menjual tanpa internet. Penjualan disimpan di HP dan dikirim sendiri begitu internet tersambung lagi.

Tanda sinkron di kanan atas:

- centang: semua sudah terkirim (**Tersinkron**);
- awan dicoret: HP tidak tersambung (**Luring**);
- angka: jumlah data yang belum terkirim. Angka yang sama tampil di menu **Transaksi**;
- tanda seru merah: ada data yang ditolak server. Laporkan ke pemilik.

Ketuk tanda itu untuk membuka **Status sinkron**, lalu ketuk **Kirim sekarang** untuk mengirim saat itu juga. Di **Transaksi**, setiap penjualan bertanda **Menunggu dikirim** atau **Terkirim**.

Yang perlu internet: masuk pertama di HP ini, membuat PIN baru, dan semua persetujuan atasan, termasuk pembatalan.

Batas waktu tanpa internet:

- Sesudah 72 jam, layar memperingatkan: **Luring … Sambungkan ke internet agar data terkirim; penjualan diblokir setelah … jam luring.**
- Sesudah 168 jam (7 hari), penjualan berhenti dengan pesan **Penjualan diblokir**. Data tetap aman di HP. Sambungkan HP ke internet, lalu ketuk **Sambungkan dan sinkron**. Selama itu, pesanan tertahan, kas masuk dan keluar, dan tutup shift tetap bisa.

Angka 72 dan 168 jam adalah bawaan. Pesan di layar menyebut batas outlet Anda.

Penjualan yang belum terkirim hanya ada di HP ini. Jangan hapus aplikasi atau datanya sebelum semuanya terkirim.

Bila jam HP berbeda lebih dari 5 menit dari server, layar menulis **Jam perangkat berbeda … dari server. Perbaiki jam agar laporan akurat.** Ketuk **Atur jam**, lalu betulkan tanggal dan jamnya.

## 12. Kas masuk dan kas keluar

Catat setiap uang yang masuk ke laci atau keluar dari laci di luar penjualan.

1. Buka **Shift**, lalu ketuk **Kas masuk** atau **Kas keluar**.
2. Pilih jenisnya, misalnya **Tambah uang kembalian**, **Pengeluaran operasional**, atau **Setoran ke pemilik**.
3. Isi **Jumlah**, juga **Catatan** bila perlu.
4. Ketuk **Simpan**. Layar menulis, misalnya, **Kas keluar Rp50.000 tersimpan**.

Tanpa persetujuan, kasir boleh mencatat sampai Rp200.000 sekali catat dan Rp500.000 dalam satu shift. Di atas itu, tombolnya menjadi **Minta persetujuan** (lihat [bagian 6](#6-persetujuan-atasan)). Semua catatan tampil di **Kas masuk dan keluar**.

## 13. Tutup shift

Tutup shift di akhir kerja. Aplikasi tidak pernah menunjukkan berapa uang yang seharusnya ada di laci. Hitung apa adanya.

1. Buka **Shift**.
2. Hitung semua uang di laci, termasuk koin.
3. Isi hasilnya di **Uang dihitung**, lalu ketuk **Lanjut**.
4. Periksa angkanya di **Periksa sebelum dikunci**. Bila salah, ketuk **Ubah hitungan**.
5. Ketuk **Tutup shift**.

Bila hitungan Anda tidak cocok dengan catatan, aplikasi bertanya sekali: **Jumlah tidak sesuai dengan catatan sistem. Hitung ulang uang di laci?** Ketuk **Hitung ulang** untuk menghitung lagi, atau **Tetap tutup** bila Anda yakin.

Hasilnya **Shift ditutup** dengan cap **PAS** atau **SELISIH**. Besar selisihnya tidak tampil di HP. Pemilik, admin, dan manajer melihatnya di back-office, di Shift dan kas › Shift.

Bila Anda mengisi Rp0, layar menulis **Uang dihitung Rp0. Pastikan laci memang kosong.** Ketuk **Ya, benar** bila laci memang kosong.

Sesudah itu, layar kembali menampilkan **Mulai shift** untuk shift berikutnya.

## 14. Ganti kasir dan meninggalkan kasir

- Untuk berganti kasir, ketuk kotak inisial Anda di kanan atas, atau **Lainnya** › **Ganti operator**. Kasir berikutnya mengetuk namanya dan mengetik PIN-nya.
- Salah ketuk? Nama Anda bertanda **Kembali tanpa PIN**. Ketuk nama itu untuk kembali.
- Tidak ada tombol keluar. Sebelum meninggalkan kasir, ketuk kotak inisial Anda. Nama Anda masih bertanda **Kembali tanpa PIN** sampai layar tidak disentuh 2 menit. Sesudah itu, masuk lagi perlu PIN.

Ganti operator tidak menutup shift. Kasir berikutnya menjual di shift yang sama, dan setiap penjualan mencatat siapa yang menjual. Bila laci berpindah tangan, tutup shift dulu, lalu kasir berikutnya membuka shift sendiri.

## 15. Bila ada masalah

Tanyakan ke pemilik atau manajer. Sebutkan apa yang sedang Anda kerjakan, pesan di layar persis seperti tertulis, nomor transaksi bila ada, dan jamnya. Bila diminta, buka **Lainnya** › **Status sinkron**, ketuk **Salin diagnostik**, lalu kirimkan hasilnya.

- **PIN terkunci. Minta manajer mengatur ulang.** Minta PIN Anda diatur ulang (lihat [Lupa PIN](#lupa-pin)).
- **Perangkat terkunci karena terlalu banyak PIN salah. Sambungkan perangkat ke internet, lalu masuk lagi; bila masih terkunci, waktu tunggunya akan tampil.** Lakukan seperti pesannya. Kuncinya berakhir sendiri (lihat [Bila PIN salah](#bila-pin-salah)).
- **Belum ada operator di stasiun ini**: sambungkan HP ke internet. Bila tetap kosong, minta pemilik menambahkan staf di outlet ini.
- **Katalog belum tersinkron. …**: sambungkan HP ke internet dan tunggu produk terunduh.
- **Outlet ini tidak menerima metode bayar apa pun. …**: minta pemilik mengaktifkan cara bayar di back-office, Pengaturan › Metode bayar.
- **Penjualan diblokir**: lihat [bagian 11](#11-saat-internet-putus).
- **Dokumen ini ditolak karena ada data yang tidak valid. Salin diagnostik lalu hubungi pemilik toko.** Lakukan seperti pesannya.
- **Langganan lisensi server toko ini sudah berakhir. Kasir berhenti menjual pada … bila lisensi tidak diperpanjang.** Beri tahu pemilik hari itu juga.
- **Lisensi tidak berlaku**: data di HP aman. Periksa tanggal dan jam HP, lalu beri tahu pemilik atau pengelola server. Langkah untuk pengelola ada di [Mengatasi masalah](masalah.md#kasir-menampilkan-lisensi-tidak-berlaku).
- **Pasangkan perangkat** atau **Sesi perangkat berakhir. Pasangkan ulang perangkat ini; data di HP tidak hilang.** Panggil pengelola untuk memasangkan ulang lewat **Pindai QR aktivasi**.
- **Data di perangkat tidak bisa dibuka**: ketuk **Coba lagi**. Bila tetap gagal, hubungi pengelola. Jangan pasang ulang aplikasi sendiri.
- Aplikasi tertutup di tengah penjualan: buka lagi. Layar menulis **Keranjang yang belum selesai dipulihkan**.
- Struk tidak keluar: lihat [bagian 5](#5-struk).
