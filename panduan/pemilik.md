# Panduan harian pemilik

Panduan ini untuk pemilik dan manajer toko, kafe, dan warung yang memakai Slorog Mandiri. Isinya pekerjaan sehari-hari di back-office: memantau penjualan dan kas laci, mengurus stok, membaca laporan, dan mengatur toko. Pemasangan server, staf pertama, dan kasir pertama dibahas di panduan [Memasang](pasang.md).

Back-office dibuka di peramban, di alamat yang diberikan tim IT Anda. Menu ada di sisi kiri. Di HP, ketuk ikon menu di bagian atas layar. Dasbor, daftar transaksi, shift, stok, dan perangkat memperbarui angkanya sendiri setiap 30 detik selama halamannya tampil.

## Masuk dan menjaga akun

### Masuk dan keluar

1. Buka alamat back-office, isi **Email** dan **Kata sandi**, lalu pilih **Masuk**.
2. Bila verifikasi dua langkah sudah aktif, ketik kode 6 digit dari aplikasi autentikator di ponsel, lalu pilih **Verifikasi**. Centang **Ingat perangkat ini selama 30 hari** hanya di komputer Anda sendiri.
3. Ponsel tidak terbawa atau hilang? Pilih **Ponsel tidak ada? Pakai kode pemulihan**, lalu ketik salah satu kode pemulihan. Setiap kode berlaku sekali.

Untuk keluar, buka menu akun, yaitu inisial dan nama Anda (di HP, ada di dalam menu), lalu pilih **Keluar**. Penjualan di perangkat kasir tetap berjalan.

### Verifikasi dua langkah

Pemilik dan Admin wajib memakai verifikasi dua langkah. Sepekan setelah akun dibuat, back-office hanya bisa dipakai untuk mengaktifkannya. Siapkan aplikasi autentikator di ponsel, lalu:

1. Pilih **Aktifkan sekarang** pada pengingat di atas halaman, atau buka menu akun › **Akun**.
2. Di kartu **Verifikasi dua langkah**, isi **Kata sandi saat ini**, lalu pilih **Lanjut**.
3. Di aplikasi autentikator, ketuk Tambah atau +, lalu pindai QR di layar. QR ini berlaku 10 menit. Bila lewat, pilih **Mulai lagi**.
4. Ketik kode yang tampil di aplikasi pada **Kode 6 digit dari aplikasi**, lalu pilih **Aktifkan**.
5. Simpan 10 kode pemulihan di pengelola kata sandi, atau cetak dan simpan terpisah dari ponsel. Centang **Saya sudah menyimpan kode pemulihan di tempat yang aman**, lalu pilih **Selesai**.

Mengganti kata sandi membuat semua peramban yang diingat kembali meminta kode.

### Konfirmasi kata sandi

Tindakan penting meminta kata sandi Anda lagi bila konfirmasi terakhir sudah lebih dari 5 menit yang lalu. Contohnya:

- membuat kode pasangan kasir;
- menyimpan pengaturan harga;
- mengubah struk atau Mode F&B;
- mengunduh data toko;
- menambah staf yang berakses back-office atau berperan selain Kasir dan Dapur;
- mengganti peran atau surel staf.

Di dialog **Konfirmasi kata sandi**, isi **Kata sandi**. Bila verifikasi dua langkah aktif, isi juga **Kode autentikator**. Pilih **Konfirmasi**, dan tindakannya langsung dilanjutkan.

### Kata sandi dan PIN persetujuan

Keduanya diatur di menu akun › **Akun**.

- **Kata sandi**: isi **Kata sandi saat ini** dan **Kata sandi baru**, lalu pilih **Ganti kata sandi**. Kata sandi baru 12–128 karakter, tanpa nama atau surel Anda. Sesi akun ini di perangkat dan peramban lain langsung diakhiri.
- **PIN persetujuan**: PIN untuk menyetujui pembatalan dan kas di atas batas, langsung di perangkat kasir. Atur PIN ini di aplikasi kasir: Lainnya › PIN persetujuan, lalu masukkan kata sandi dan kode dari aplikasi autentikator. Kartu **PIN persetujuan** di halaman Akun mendaftar perangkatnya, paling banyak 5. Bila perangkat hilang atau berpindah tangan, pilih ikon cabut di barisnya, lalu **Cabut**. Persetujuan yang ditandatangani sebelum dicabut tetap berlaku.

## Setiap hari

### Dasbor

Dasbor adalah halaman pertama back-office. Pilih rentangnya: **Hari ini**, **7 hari**, atau **30 hari**.

Bagian atas memuat:

- **Omzet hari ini**, atau omzet 7 dan 30 hari terakhir;
- **Tunai** dan **QRIS** beserta porsinya;
- **Jumlah transaksi** dan **Rata-rata per nota**.

Tanda "Di server" beserta jamnya menunjukkan sampai kapan omzet dihitung. Setiap angka bisa dipilih untuk membuka transaksi di baliknya.

Pilih **Rincian** untuk melihat omzet per metode bayar. Pada rentang hari ini, rincian juga memuat omzet kemarin sehari penuh. Dasbor hanya menghitung penjualan yang sudah sampai di server, jadi penjualan kasir yang belum tersinkron menyusul.

Di bawahnya ada **Omzet per jam**, **Produk teratas**, dan **Transaksi terbaru**. Pada rentang 7 dan 30 hari, grafiknya menjadi **Omzet per hari**; ketuk batangnya untuk melihat nota hari itu.

### Perlu perhatian

Daftar **Perlu perhatian** mengumpulkan hal yang perlu ditindak. Hal dari kemarin bertanda **Kemarin**. Bila semuanya beres, tampil cap **BERES** dan "Tidak ada yang perlu ditindak hari ini."

- Kas kurang atau lebih, dengan cap **SELISIH**: kas yang dihitung saat tutup shift tidak sama dengan perkiraan. Buka shift-nya, lalu bicarakan dengan kasirnya.
- Kas masuk atau kas keluar bertanda **Di atas batas**, **Penyetuju tidak sah**, atau **Tanpa tanda tangan**: uangnya sudah bergerak tanpa persetujuan yang sah. Server tetap mencatatnya dan menandainya. Tanyakan alasannya kepada kasir. Batasnya ada di [Pembatalan dan batas kas](#pembatalan-dan-batas-kas).
- Perangkat tertinggal sinkron, bertanda **Tertunda**: perangkat dengan shift berjalan tidak mengirim kabar lebih dari 15 menit, atau perangkat mana pun lebih dari 24 jam. Penjualannya tetap tercatat di perangkat dan tiba di server begitu tersambung internet. Periksa apakah perangkat menyala dan tersambung internet.
- Data bertanda **Ditolak** atau **Tertahan**: data yang ditolak server tidak masuk laporan maupun kas. Hubungi dukungan Slorog agar datanya diperiksa dan dipulihkan. Data yang tertahan diterapkan sendiri begitu server siap. Bila masih tertahan besok, hubungi dukungan Slorog.
- Nota dibatalkan, dengan cap **BATAL**: nilai, jam, alasan, yang membatalkan, dan yang menyetujui. Lima pembatalan terakhir setiap hari tampil di sini. Selebihnya ada di tab **Dibatalkan** pada halaman Transaksi.
- Rekonsiliasi dengan angka yang tidak cocok: penjualannya tetap tersimpan. Hubungi dukungan Slorog agar penyebabnya dicari.
- Penjualan bertanda **Terlambat**: penjualan itu tiba setelah harinya dikunci. Nilainya dihitung pada hari berikutnya yang masih terbuka, dan laporan hari yang dikunci tidak berubah.

### Kas laci di dasbor

**Kas laci per shift** menampilkan sampai tiga shift hari ini:

- **BERJALAN**: shift masih buka. Tampil kas awal, penjualan tunai, kas masuk, kas keluar, dan **Perkiraan di laci**.
- **PAS** atau **SELISIH**: shift sudah ditutup. Tampil perkiraan di laci, kas yang dihitung, dan selisihnya.

Pilih **Lihat semua shift** untuk daftar lengkapnya.

### Transaksi

Buka Penjualan. Halaman **Transaksi** memuat penjualan yang sudah diterima server dari perangkat kasir.

1. Pilih **Tanggal**: Hari ini, Kemarin, 7 hari terakhir, 30 hari terakhir, Bulan ini, atau Bulan lalu. Untuk rentang lain, klik tanggal mulai, lalu tanggal akhir di kalender.
2. Cari nomor nota atau nama kasir, atau saring dengan **Kasir** dan **Metode bayar**. **Hapus filter** mengembalikan daftar lengkap.
3. Klik nomor nota untuk membuka **Detail transaksi**. Isinya:
   - **Ringkasan**: bruto, diskon, pajak, biaya layanan, pembulatan, dan total;
   - **Barang**;
   - **Pembayaran**, beserta nomor referensinya;
   - **Jejak**: waktu di perangkat dan waktu diterima server;
   - **Pembatalan**, bila nota dibatalkan.

Diskon manual tampil di ringkasan beserta alasannya dan nama yang menyetujuinya. Nota bertanda **luring** dibuat saat kasir tanpa internet, lalu dikirim begitu tersambung.

Back-office hanya menampilkan nota. Pembatalan dilakukan di aplikasi kasir.

### Pembatalan dan batas kas

Kasir membatalkan nota di aplikasi kasir dengan alasan Salah input item, Salah metode bayar, Harga salah, Pelanggan batal, atau Lainnya. Pembatalan perlu disetujui:

- Pemilik dan Admin boleh menyetujui pembatalan apa pun.
- Manajer boleh menyetujui pembatalan transaksi orang lain, paling banyak Rp2.000.000.
- Kasir hanya bisa meminta.

Penyetuju memilih namanya di perangkat kasir itu, lalu memasukkan PIN persetujuannya. Karena itu, atur PIN persetujuan di setiap perangkat tempat Anda perlu menyetujui.

Batas kas masuk dan kas keluar berlaku untuk siapa pun yang mencatat di kasir:

- Tanpa persetujuan: paling banyak Rp200.000 per catatan dan Rp500.000 per shift.
- Di atas itu: catatan perlu ditandatangani dengan PIN persetujuan Pemilik, Admin, atau Manajer, juga bila atasan sendiri yang mencatat.

Catatan kas tanpa persetujuan yang sah tetap tersimpan dan muncul di Perlu perhatian. Batas ini tidak bisa diubah di back-office.

### Shift dan kas

Buka Shift dan kas. Halaman **Shift** mendaftar shift kasir per perangkat. Shift dibuka dan ditutup di aplikasi kasir.

1. Saring dengan **Tanggal**, cari kasir atau stasiun, atau pilih **Kas laci**: Pas, Ada selisih, atau Tanpa hitungan.
2. Tab **Berjalan** memuat shift yang masih buka. Tab **Ditutup** memuat yang sudah selesai.
3. Klik nama kasir untuk membuka rincian shift.

Kartu **Kas laci** memuat kas awal, penjualan tunai, refund tunai, kas masuk, kas keluar, kas yang diharapkan, kas yang dihitung, dan selisihnya. Selisih minus berarti kas kurang, plus berarti kas lebih. Selama shift berjalan, angkanya bertambah setiap kali perangkat kasir tersinkron. Sesudah shift ditutup, angkanya sudah lengkap.

Daftar **Kas masuk dan keluar** memuat setiap catatan kas: kategori dan alasannya, yang mencatat, dan yang menyetujui.

## Stok

Stok dicatat per outlet. Halaman stok hanya memuat produk yang stoknya dilacak.

### Mulai melacak stok

1. Buka Katalog › Produk, lalu ubah produknya.
2. Di bagian **Stok**, nyalakan **Lacak stok**. Pilih **Satuan stok**, lalu isi **Stok minimum (opsional)** agar barang yang menipis tampil sebagai Di bawah minimum.
3. Simpan produk. Stok yang baru dilacak mulai dari 0. Catat stok awalnya lewat penerimaan barang atau opname.

Kasir tetap bisa menjual saat stok habis, dan penjualannya ditandai.

### Ringkasan

Stok › Ringkasan memuat **Nilai persediaan**, jumlah barang **Di bawah minimum**, dan jumlah barang yang **Habis**. Pakai tab untuk melihat barang di bawah minimum atau yang habis saja. Klik nama barang untuk membuka kartu stoknya.

### Penerimaan barang

1. Di Stok › Ringkasan, pilih **Penerimaan barang**.
2. Isi **Tanggal**. Bila barangnya dari pemasok, pilih **Pemasok**: nilainya masuk hutang pemasok itu saat diposting (lihat [Pembelian dan hutang](#pembelian-dan-hutang)). Isi **Catatan** bila perlu, misalnya nomor faktur pemasok.
3. Di **Pindai barcode atau cari produk**, ketik nama produk atau pindai barcodenya.
4. Isi **Jumlah** dan **Harga beli (Rp)** setiap barang. Untuk barang yang punya satuan lain, pilih **Satuan**-nya, misalnya dus. Stok bertambah dalam satuan dasar. Bila barangnya punya tanggal kedaluwarsa, isi juga **Kedaluwarsa** (lihat [Kedaluwarsa](#kedaluwarsa)).
5. Pilih **Simpan draf** untuk melanjutkan nanti, atau **Posting** untuk menambah stok.

Barang tanpa harga beli masuk dengan biaya 0, jadi HPP-nya tidak lengkap. Pilih **Isi harga beli** untuk melengkapinya sebelum posting. Setelah diposting, dokumen terkunci. Kesalahan dikoreksi lewat dokumen baru atau opname.

### Stok keluar

Stok keluar mencatat barang yang berkurang bukan karena dijual.

1. Di Stok › Ringkasan, pilih **Stok keluar**.
2. Pilih **Alasan (wajib)**: Rusak, Kedaluwarsa, Hilang, Pemakaian internal, atau Lainnya. Untuk Lainnya, isi **Catatan (wajib)**.
3. Tambahkan barang dan jumlahnya, lalu pilih **Posting**.

Semua penerimaan dan stok keluar terdaftar di Stok › Dokumen. Tab **Draf** memuat yang belum diposting. Buka draf untuk melanjutkannya, atau buang dengan ikon **Buang draf**.

### Opname

Opname mencocokkan stok tercatat dengan barang di rak.

1. Buka Stok › Opname. Di kartu **Mulai opname**, pilih **Cakupan** (semua produk berlacak atau satu kategori) dan **Tanggal**. Isi **Catatan** bila perlu, lalu pilih **Mulai opname**.
2. Di **Lembar hitung**, cari barang, lalu ketik hasilnya di kolom **Hitung** begitu barang itu selesai dihitung. Hasil hitung tersimpan sendiri saat Anda mengetik. Toko boleh tetap berjualan selama opname.
3. Pakai **Tampilkan** untuk melihat barang yang belum dihitung atau yang ada selisihnya.
4. Pilih **Posting opname**. Stok disesuaikan dengan hasil hitung, dan barang yang belum dihitung tidak berubah. Setelah diposting, opname terkunci. Koreksi lewat opname baru.

Bila ada kasir yang belum mengirim semua penjualannya, lembar hitung memperingatkannya. Sinkronkan kasir itu dulu sebelum posting. Opname yang tidak jadi dibuang dengan ikon **Batalkan opname**.

### Kartu stok

Kartu stok memuat sisa sekarang, stok minimum, biaya rata-rata, dan nilai persediaan satu barang. Di bawahnya tercatat setiap gerakan barang itu, misalnya penjualan, penerimaan, stok keluar, opname, dan pembatalan, beserta saldo sesudahnya. Klik nama barang di Ringkasan untuk membukanya.

### Pemasok

Buka Stok › Pemasok, lalu pilih **Tambah pemasok**. Hanya **Nama pemasok** yang wajib. Nama kontak, telepon, email, alamat, dan catatan, misalnya hari kirim atau syarat bayar, boleh dikosongkan.

Daftar pemasok memuat hutang setiap pemasok. Buka satu pemasok untuk melihat hutangnya, PO yang masih berjalan, pesanan pembelian, penerimaan barang, dan pembayaran kepadanya. Pemasok yang tidak dipakai lagi diarsipkan dengan ikon **Arsipkan**; PO yang sudah ada tetap bisa diterima dan dibayar. Jumlah hutang dan pembayaran hanya tampil bagi yang boleh melihat HPP.

### Pembelian dan hutang

Pesanan pembelian (PO) mencatat barang yang dipesan ke pemasok. Hanya produk yang stoknya dilacak yang bisa dipesan.

1. Buka Stok › Pembelian, lalu pilih **Pesanan baru**.
2. Pilih **Pemasok (wajib)**. Bila perlu, isi **Perkiraan datang** dan **Catatan**.
3. Di **Pindai barcode atau cari produk**, tambahkan barangnya. Isi **Jumlah**, pilih **Satuan**, misalnya dus, lalu isi **Harga beli (Rp)** per satuan itu.
4. Pilih **Simpan draf** untuk melanjutkan nanti, atau **Kirim ke pemasok**.

Setelah dikirim, barang, satuan, dan harganya terkunci. Jumlahnya masih bisa diubah dengan **Ubah jumlah** sampai barang pertama diterima. Stok dan hutang baru berubah saat barang diterima.

**Terima barang.** Saat barang datang, buka pesanannya, lalu pilih **Terima barang**. Isi jumlah yang datang di kolom **Diterima**; kosongkan atau isi 0 untuk barang yang belum datang. Harga beli terisi harga PO; ubah bila tagihan pemasok berbeda. Isi **Tanggal terima** dan **Catatan** bila perlu, misalnya nomor surat jalan, lalu pilih **Simpan penerimaan**. Stok bertambah dalam satuan dasar, jadi 1 dus isi 40 menambah 40 pcs. Pesanan yang baru datang sebagian tetap terbuka untuk sisanya. Bila sisanya tidak akan datang, pilih ikon **Tutup pesanan**. Pesanan yang belum menerima barang apa pun dihentikan dengan ikon **Batalkan pesanan**. Keduanya meminta alasan.

**Bayar.** Hutang ke pemasok adalah nilai penerimaan yang sudah diposting dikurangi pembayaran kepadanya. Pilih **Bayar** di pesanan atau di halaman pemasok. Isi **Tanggal bayar**, **Jumlah (Rp)**, dan **Cara bayar**. Bila perlu, pilih PO-nya di **Untuk PO** dan isi **Referensi**, misalnya nomor bukti transfer. Lalu pilih **Simpan pembayaran**. Pembayaran yang salah dicatat dibatalkan dengan ikon **Batalkan pembayaran** beserta alasannya, tidak dihapus.

Contoh: PO 2 dus mi instan seharga Rp110.000 per dus. Datang 1 dus, lalu dibayar Rp50.000. Hutang ke pemasok itu Rp60.000, yaitu Rp110.000 dikurangi Rp50.000, dan 1 dus masih ditunggu.

### Kedaluwarsa

Tanggal kedaluwarsa dicatat per baris penerimaan, dan setiap baris yang bertanggal menjadi satu batch. Tanggalnya opsional: isi bila barangnya punya tanggal kedaluwarsa.

- Di **Penerimaan barang**, isi kolom **Kedaluwarsa** di baris barangnya sebelum **Posting**.
- Di **Terima barang** sebuah pesanan, isi **Kedaluwarsa** di baris yang datang. Detail pesanan menampilkan **Kedaluwarsa terdekat** setiap penerimaannya.

Buka Stok › Kedaluwarsa untuk melihat barang yang kedaluwarsa dalam 30 hari atau sudah lewat, yang paling dekat dulu. Ganti rentangnya dengan tab **7 hari** atau **90 hari**. Setiap baris memuat barangnya, tanggal kedaluwarsa, **Sisa**, dan **Dokumen asal**. Di bawah tanggal tertulis **Lewat N hari** bila sudah kedaluwarsa N hari, **Hari ini** bila kedaluwarsa hari ini, atau **N hari lagi** bila belum. Yang sudah lewat ditandai bingkai dan ikon peringatan, dan yang kedaluwarsa dalam 7 hari ditandai ikon kalender. Batch yang sisanya habis tidak tampil lagi.

Penjualan, stok keluar, dan opname yang menurunkan stok memakai stok tanpa tanggal kedaluwarsa lebih dulu, lalu batch yang paling dekat kedaluwarsanya. Barang kedaluwarsa yang dibuang dicatat lewat **Stok keluar** dengan alasan **Kedaluwarsa**. Stok keluar ini langsung mengurangi batch, yang paling dekat kedaluwarsanya dulu.

Contoh: susu UHT diterima dua kali, 10 pcs kedaluwarsa 1 Maret dan 10 pcs kedaluwarsa 1 April. Setelah 12 pcs terjual, batch 1 Maret habis dan batch 1 April bersisa 8 pcs.

## Laporan

Buka Laporan. Halaman **Laporan penjualan** memuat penjualan yang sudah diterima server, menurut tanggal bisnis outlet. Rentang awalnya bulan ini.

1. Pilih **Tanggal**. Rentang paling panjang 92 hari.
2. Baca **Ringkasan**: Transaksi, Omzet, Pajak, Layanan, dan Dibatalkan. Omzet adalah tagihan nota yang tidak dibatalkan, termasuk pajak, biaya layanan, dan pembulatan, sebelum biaya metode bayar.
3. **Per hari** memuat angka setiap hari. Klik tanggalnya untuk membuka transaksinya.
4. **Per metode bayar** memuat jumlah transaksi dan nilainya untuk setiap metode.
5. Untuk pembukuan, pilih ikon **Unduh CSV** di kartu Ringkasan. Berkasnya memuat transaksi dan omzet per hari, lalu total, pajak, layanan, dan nilai yang dibatalkan.

## Mengatur toko

### Outlet dan pajak

Buka Pengaturan › Outlet dan pajak. Perubahan berlaku untuk penjualan baru setelah perangkat kasir menyinkron. Penjualan lama memegang aturannya sendiri.

Kartu **Outlet** memuat:

- **Nama outlet** dan **Alamat**;
- **Zona waktu**: WIB, WITA, atau WIT. Zona ini menentukan tanggal bisnis penjualan;
- **Pergantian hari bisnis**: penjualan sebelum jam ini masuk ke hari sebelumnya. Paling lambat pukul 06.00.

Pilih **Simpan outlet**.

Kartu **Pajak, biaya layanan, dan pembulatan** hanya bisa diubah Pemilik dan Admin:

- **Nama pajak**: misalnya PBJT untuk makanan dan minuman, atau PPN bila PKP.
- **Tarif pajak (%)**: 0 bila tidak memungut pajak. Tarif PBJT paling tinggi 10%.
- **Harga jual di katalog**: Belum termasuk pajak (pajak ditambahkan), atau Sudah termasuk pajak.
- **Biaya layanan (%)**: 0 bila tidak ada, paling tinggi 25%. Centang **Pajak juga atas biaya layanan** bila pajak dikenakan juga pada biaya layanan.
- **Pembulatan tunai**: Tanpa pembulatan, Ke terdekat, Ke bawah, atau Ke atas, dengan **Kelipatan** Rp1 sampai Rp1.000. Hanya bagian yang dibayar tunai yang dibulatkan.

Pilih **Simpan pengaturan harga**. Produk tertentu bisa dibebaskan lewat **Bebas pajak** atau **Bebas biaya layanan** di formulir produk.

### Menambah outlet

Lisensi memuat jumlah outlet yang Anda bayar. Selama masih ada sisa, Pemilik menambah outlet sendiri:

1. Buka Pengaturan › Outlet dan pajak, lalu pilih **Tambah outlet**.
2. Isi **Nama outlet** dan **Zona waktu**, lalu pilih **Tambah outlet**.
3. Back-office membuka pengaturan outlet baru itu. Isi alamatnya untuk struk, atur pajak dan biaya layanannya, lalu simpan.
4. Pasangkan HP kasir untuk outlet itu di Tim dan perangkat › Perangkat. Pilih outlet barunya saat menyetujui.
5. Tugaskan staf ke outlet itu di Tim dan perangkat › Staf.

Dengan lebih dari satu outlet, pilihan **Outlet** di bagian atas back-office menentukan outlet yang Anda lihat, atau **Semua outlet**.

Bila semua outlet di lisensi sudah terpakai, **Tambah outlet** menjelaskan caranya: minta Slorog menambah jumlah outlet lewat dukungan@slorog.id, lalu buka Pengaturan › Lisensi dan pilih **Periksa lisensi sekarang**.

### Metode bayar

Buka Pengaturan › Metode bayar. Metode yang aktif tampil di layar bayar kasir setelah perangkat menyinkron. Bawaannya hanya Tunai yang aktif. QRIS, Transfer bank, dan Kartu debit/kredit masih nonaktif.

1. Nyalakan sakelar di kolom **Di layar bayar** sampai tertulis **Aktif**.
2. Untuk mematikan metode, matikan sakelarnya, lalu pilih **Nonaktifkan**.

Hanya Pemilik dan Admin yang bisa mengubahnya. Untuk QRIS, Transfer bank, dan Kartu debit/kredit, kolom **Nomor referensi** bertuliskan "Wajib diisi kasir": kasir mengisi nomor referensi setiap pembayaran.

Untuk QRIS, kasir menunjukkan QRIS cetak milik toko kepada pelanggan.

### Struk

Buka Pengaturan › Struk. Perubahan berlaku untuk penjualan baru setelah perangkat kasir menyinkron.

1. Pilih desain: Klasik, Arsip, Ringkas, atau Tegas. Desain itu langsung dipakai dan bercap **DIPAKAI**.
2. Di **Logo struk**, pilih **Pilih gambar** (PNG, JPEG, atau WebP, sampai 2 MB), lalu **Simpan logo**. Tepi putihnya dipangkas, lalu gambar diperkecil sampai 300 × 120 titik.
3. Isi **Kepala struk** (di bawah nama dan alamat) dan **Kaki struk** (ucapan atau kebijakan toko). Masing-masing paling banyak 200 karakter dan 6 baris. Pilih **Simpan teks struk**.

Pratinjau 58 mm menunjukkan hasil cetaknya.

### Mode F&B

Mode F&B untuk kafe dan warung yang memakai tiket dapur. Buka Pengaturan › Mode F&B.

1. Nyalakan sakelarnya sampai tertulis **Menyala**. Kasir di outlet ini lalu mencetak tiket dapur tanpa harga saat pesanan ditahan dan saat dibayar. Tiket susulan hanya memuat barang yang belum dikirim dan bertanda TAMBAHAN.
2. Di kartu **Rute tiket dapur**, pilih Dapur, Bar, atau Tidak dicetak untuk setiap kategori, lalu pilih **Simpan rute**.

Barang tanpa kategori masuk ke dapur. Rute bar memakai printer dapur bila kasir tidak punya printer bar. Printer dapur dan bar dipasang di menu Printer aplikasi kasir.

### Katalog

**Produk.** Buka Katalog › Produk › **Tambah produk**.

1. Di **Info dasar**, isi **Nama produk**, **Kategori**, **Deskripsi**, dan **Nomor urut**.
2. Di **Varian, SKU, barcode, dan harga**, isi harga varian Standar. Untuk ukuran atau rasa lain, pilih **Tambah varian**. Setiap varian punya SKU, barcode, dan harga sendiri.
3. Bila perlu, nyalakan **Harga diketik kasir** untuk jasa atau barang yang harganya berubah-ubah. Nyalakan **Jumlah desimal** untuk barang yang dijual per berat atau ukuran, seperti gula curah per kg.
4. Atur **Stok** (lihat [Stok](#stok)), **Keadaan**, serta **Pajak dan biaya layanan**.
5. Pilih **Simpan produk**.

Produk yang tidak dijual lagi diarsipkan dengan ikon **Arsipkan**, sehingga tidak tampil di kasir. Kembalikan dari tab **Diarsipkan** dengan ikon **Pulihkan**.

**Satuan dan harga grosir.** Barang yang juga dijual per dus, renteng, atau satuan lain diatur di folder **Satuan dan harga grosir**. Folder ini muncul setelah produk disimpan. Stok selalu dihitung dalam satuan dasar, misalnya pcs.

1. Buka produknya, lalu folder **Satuan dan harga grosir**.
2. Di **Satuan lain**, pilih **Tambah satuan**. Isi **Nama satuan**, misalnya dus, **Isi** dalam satuan dasar, misalnya 40, **Harga (Rp)**, dan **Barcode** dus itu bila ada.
3. Di **Harga grosir**, pilih **Tambah harga grosir**. Isi **Mulai**, misalnya 12 pcs, dan harga per satuan dasar, misalnya Rp3.200.
4. Pilih **Simpan perubahan**.

Batas grosir dihitung per transaksi, bersama isi dus atau satuan lain yang ikut dibeli. Harga grosir berlaku untuk barang yang dijual per satuan dasar; dus tetap seharga dusnya. Contoh: mi instan Rp3.500 per pcs, dus isi 40 Rp120.000, dan grosir mulai 12 pcs Rp3.200. Pembeli 12 pcs membayar Rp38.400. Pembeli 1 dus dan 3 pcs membayar Rp120.000 ditambah 3 × Rp3.200, jadi Rp129.600. Satuan lain dan harga grosir butuh aplikasi kasir rc.38 atau yang lebih baru; aplikasi lama tidak mengenal barcode satuan lain dan menjual dengan harga biasa. Produk dengan **Harga diketik kasir** tidak memakai satuan lain dan harga grosir.

**Kategori.** Di Katalog › Kategori, ketik nama di **Kategori baru**, lalu pilih **Tambah**. Kasir menampilkan kategori menurut urutan daftar. Untuk memindahkan kategori, seret pegangannya atau pakai panah naik dan turun. Kategori yang masih berisi produk aktif tidak bisa diarsipkan.

**Impor CSV.** Impor CSV memasukkan banyak produk sekaligus. Hanya Pemilik dan Admin yang bisa memakainya.

1. Buka Katalog › Impor CSV, lalu pilih **Unduh templat CSV**.
2. Isi satu baris untuk satu varian. Kolom nama dan harga wajib. Kategori yang belum ada dibuat otomatis. Baris dengan nama yang sama menjadi varian satu produk.
3. Simpan sebagai CSV UTF-8, sampai 5 MB, dengan pemisah koma atau titik koma.
4. Ikuti tiga langkahnya: **Pilih berkas**, **Cocokkan kolom**, lalu **Periksa dan impor**.

Produk yang sudah ada di katalog dengan nama, SKU, atau barcode yang sama tidak diimpor lagi. Bila ada baris bermasalah, centang **Lewati baris bermasalah dan impor sisanya**.

### Staf

Buka Tim dan perangkat › Staf. Staf masuk ke kasir dengan PIN, atau ke back-office dengan surel dan kata sandi. Kasir tidak perlu surel.

1. Di kartu **Tambah staf**, isi **Nama**, **Peran**, **Outlet**, dan **PIN kasir**. PIN kasir 6–12 digit, tanpa urutan atau angka berulang.
2. Bila staf perlu membuka back-office, centang **Beri akses back-office (email dan kata sandi)**, lalu isi **Email** dan **Kata sandi** (minimal 12 karakter).
3. Pilih **Tambah staf**.

Peran yang tersedia: Pemilik, Admin, Manajer, Kasir, Dapur, dan Pengamat. Toko harus selalu punya paling sedikit satu pemilik aktif.

Setiap baris staf punya ikon:

- **Ubah**: mengganti nama, peran, outlet, atau surel. Mengganti peran atau surel meminta kata sandi Anda lagi.
- **Atur ulang PIN**: pilih **Buat kode sementara**. PIN lama langsung tidak berlaku. Berikan kode 6 digit yang tampil langsung kepada stafnya, karena kode itu hanya tampil sekali. Saat masuk berikutnya di perangkat kasir (perlu internet), staf mengetik kode itu, lalu memilih PIN baru sendiri.
- **Nonaktifkan**: staf tidak bisa masuk lagi ke kasir maupun back-office. Penjualan dan shift-nya tetap tersimpan. Staf bisa diaktifkan lagi dari tab **Nonaktif**.

Di baris Anda sendiri, ikon **Atur ulang PIN** membuka **Ganti PIN Anda**. Sesudah PIN diganti, semua sesi Anda diakhiri.

### Perangkat kasir

Buka Tim dan perangkat › Perangkat. Cara memasangkan perangkat kasir baru ada di panduan [Memasang](pasang.md#5-sesudah-selesai), langkah 4. Kode pasangan berlaku 15 menit dan sekali pakai. Untuk perangkat berikutnya, buat kode pasangan baru.

Daftar perangkat punya tab Aktif, Menunggu, Dipensiunkan, dan Dicabut. Kolom **Tersinkron** menunjukkan kapan perangkat terakhir mengirim data.

Bila perangkat diganti, hilang, atau dicuri:

1. Pilih ikon **Cabut akses** di baris perangkatnya.
2. Pilih yang terjadi:
   - **Diganti perangkat lain**: antrean terakhir masih boleh diunggah, lalu data lokal dihapus;
   - **Hilang atau dicuri**: langsung dicabut, dan data lokal dihapus pada kontak berikutnya.
3. Pilih **Cabut akses**. Perangkat itu tidak bisa menjual lagi.

### Riwayat keamanan

Buka Tim dan perangkat › Riwayat keamanan. Pilih **Rentang**: 7, 30, atau 90 hari terakhir. Tab **Perlu dicek** mengumpulkan gagal masuk, akun terkunci, dan sesi dipakai ulang. Tab lainnya **Masuk**, **Akses**, dan **Perangkat**.

### Data dan privasi

Buka Pengaturan › Data dan privasi, lalu pilih **Unduh data toko**. Hanya pemilik toko yang bisa mengunduhnya. Hasilnya satu berkas ZIP berisi CSV katalog, penjualan, shift dan kas, serta stok, yang terbuka di Excel atau Google Sheets. Setiap unduhan tercatat di riwayat keamanan.

### Lisensi

Buka Pengaturan › Lisensi. Kartu **Keadaan lisensi** memuat:

- keadaan: Aktif, Segera habis, Masa tenggang, Ditangguhkan, atau Belum aktif;
- organisasi, dan jumlah outlet terpakai dari jumlah yang dilisensikan;
- tanggal langganan berakhir, batas berlaku sewa, dan pemeriksaan terakhir;
- versi server, beserta versi baru bila tersedia. Tim IT memasangnya menurut panduan [Memperbarui](pembaruan.md).

Server memeriksa lisensinya sendiri setiap jam. Pemilik dan Admin juga bisa memilih **Periksa lisensi sekarang**. Bila keadaannya Belum aktif, isi **Kode lisensi** di kartu **Aktifkan server ini**, lalu pilih **Aktifkan**. Kodenya dikirim Slorog.

Jalannya langganan:

1. Tujuh hari sebelum langganan berakhir, back-office menampilkan peringatan. Perpanjang lewat dukungan@slorog.id.
2. Sesudah berakhir, ada masa tenggang 14 hari. Kasir tetap menjual.
3. Sesudah masa tenggang, kasir berhenti dan back-office hanya bisa dibaca. Data tetap utuh, dan toko aktif lagi begitu lisensi diperpanjang.

Bila server tidak bisa menghubungi server lisensi Slorog, peringatannya menyebut sampai kapan lisensi tetap berlaku. Minta tim IT memeriksa koneksi internet server menurut panduan [Mengatasi masalah](masalah.md#lisensi-tidak-berlaku).

## Bantuan

- Pertanyaan pemakaian dan perpanjangan langganan: dukungan@slorog.id.
- Masalah server, HTTPS, lisensi, atau cadangan: minta tim IT membuka panduan [Mengatasi masalah](masalah.md). Bila perlu bantuan Slorog, tim IT mengirim paket diagnosis menurut bagian [Meminta bantuan](masalah.md#meminta-bantuan).
