# 07 DeFi Dasar

## Apa itu DeFi

DeFi adalah singkatan dari Decentralized Finance, yaitu layanan keuangan yang berjalan di blockchain melalui smart contract, tanpa bank atau perantara pusat. Contoh layanan DeFi adalah menukar token, meminjamkan aset, menyediakan likuiditas, dan staking. Semua aturan layanan tersebut tertulis di dalam kode smart contract dan dapat dibaca oleh siapa pun.

DeFi memang tidak membutuhkan perantara, tetapi bukan berarti tanpa risiko. Smart contract dapat memiliki celah, harga dapat bergerak tajam, dan transaksi yang sudah terkirim tidak dapat dibatalkan. Panduan ini menjelaskan konsep dasarnya agar Anda memahami apa yang sedang Anda lakukan sebelum memakai uang sungguhan.

## Bridge jaringan

### Mengapa aset perlu dipindah antar jaringan

Setiap blockchain adalah jaringan yang terpisah. Token di jaringan Ethereum tidak dapat dipakai langsung di jaringan BNB Chain, begitu pula sebaliknya. Bridge jaringan adalah layanan yang memindahkan nilai aset dari satu jaringan ke jaringan lain.

Alasan umum orang memakai bridge:

- Token yang Anda miliki hanya tersedia di jaringan tertentu.
- Aplikasi yang ingin Anda pakai hanya berjalan di jaringan lain.
- Biaya transaksi di jaringan tujuan lebih murah daripada di jaringan asal.

### Bridge dan swap: dua hal yang berbeda

Bridge dan swap sering dikira sama karena keduanya sama sama menukar token. Padahal keduanya bekerja dengan cara yang berbeda.

| | Swap | Bridge |
|---|---|---|
| Yang berubah | Jenis token, misalnya ETH menjadi USDC | Jaringan tempat aset berada, misalnya dari Ethereum ke Solana |
| Jaringan | Tetap satu jaringan yang sama | Pindah dari satu jaringan ke jaringan lain |
| Hasil akhir | Anda memegang token yang berbeda | Anda memegang aset yang sama atau token perwakilannya, di jaringan lain |

Dua hal ini perlu diingat. Swap tidak memindahkan aset antar jaringan. Bridge tidak menukar jenis aset. Jika Anda memakai swap, token Anda tetap berada di jaringan yang sama. Jika Anda memakai bridge, aset yang sampai di jaringan tujuan adalah aset yang sama atau token perwakilannya, bukan aset jenis lain.

### Penjelasan dengan bahasa sederhana

Bayangkan ada dua pulau yang terpisah oleh laut. Pulau pertama adalah jaringan Ethereum. Pulau kedua adalah jaringan Solana.

Swap itu seperti tukar barang di pasar dalam satu pulau. Anda membawa ETH ke pasar di Pulau Ethereum, lalu menukarnya dengan USDC. Anda tetap berada di Pulau Ethereum. Barang Anda berubah, tetapi pulau Anda tidak berubah.

Bridge itu seperti menitipkan barang lalu memakai struknya di pulau lain. Anda menitipkan ETH Anda di Pulau Ethereum. ETH tersebut tidak ikut menyeberang, ia tetap tersimpan di sana. Yang Anda terima di Pulau Solana adalah struk penitipannya, yaitu wrapped ETH, yang nilainya sama dengan ETH Anda. Struk inilah yang dapat Anda pakai di Pulau Solana.

Jadi, jika jenis barangnya berubah tetapi tempatnya tetap, itu swap. Jika tempatnya berubah tetapi barangnya tetap, itu bridge.

### Cara kerja umum

Ada tiga cara kerja yang umum dipakai bridge:

1. Lock dan mint. Aset Anda dikunci di smart contract jaringan asal, lalu token perwakilan dengan nilai yang sama dicetak di jaringan tujuan. Saat Anda kembali, token perwakilan dibakar dan aset asli Anda dibuka kembali.
2. Burn dan mint. Token perwakilan di satu jaringan dibakar, lalu dicetak kembali di jaringan lain. Cara ini dipakai ketika token memang diterbitkan di beberapa jaringan sekaligus.
3. Jaringan likuiditas. Bridge memakai kumpulan dana yang sudah tersedia di kedua jaringan. Anda mengirim aset di jaringan asal, lalu menerima aset yang setara dari dana bridge di jaringan tujuan, tanpa menunggu proses pencetakan token.

Ketiga cara tersebut memiliki risiko yang berbeda, tetapi prinsipnya sama: Anda menitipkan aset pada smart contract bridge selama proses berlangsung.

### Contoh konkret: ETH dari Ethereum ke Solana

Contoh paling mudah: Anda mempunyai ETH di jaringan Ethereum, tetapi aplikasi yang ingin Anda pakai hanya berjalan di jaringan Solana. Di sini swap tidak bisa membantu. Swap hanya bekerja di dalam satu jaringan yang sama. Jika Anda menukar ETH lewat swap di Ethereum, Anda hanya menerima token lain yang tetap berada di Ethereum, misalnya USDC. ETH Anda tetap tidak bisa dipakai di Solana. Untuk memakainya di Solana, Anda harus memakai bridge.

Berikut ini langkah demi langkahnya.

1. Anda membuka bridge dan memilih ETH di jaringan Ethereum sebagai asal, dan jaringan Solana sebagai tujuan.
2. ETH Anda dikunci di smart contract bridge di jaringan Ethereum. Selama dikunci, ETH tersebut tidak dapat dipakai di tempat lain.
3. Bridge mencetak wrapped ETH di jaringan Solana dengan jumlah yang sama. Wrapped ETH adalah token perwakilan dari ETH Anda.
4. Wrapped ETH tersebut sekarang dapat Anda pakai di aplikasi Solana.
5. Jika Anda ingin SOL, Anda menukar wrapped ETH menjadi SOL lewat swap di jaringan Solana. Langkah ini adalah swap, bukan bridge, karena pertukaran terjadi di dalam satu jaringan yang sama.
6. Jika Anda ingin kembali ke jaringan Ethereum, Anda mengirim wrapped ETH ke bridge. Bridge membakar wrapped ETH tersebut, lalu membuka ETH asli Anda di jaringan Ethereum.

### Apa itu wrapped token

Wrapped token adalah token perwakilan yang dicetak oleh bridge sebagai bukti bahwa aset asli Anda sedang dikunci di jaringan asal. Nilainya mengikuti nilai aset aslinya. Wrapped ETH mengikuti harga ETH.

Cara memahaminya sederhana. Wrapped token seperti struk penitipan. Anda menitipkan barang di satu tempat dan menerima struk sebagai bukti penitipan. Selama struk itu ada di tangan Anda, barang Anda tetap tersimpan dengan aman. Jika Anda mengembalikan struk tersebut, barang asli Anda dikembalikan kepada Anda. Begitu juga dengan wrapped token. Anda dapat memakai token perwakilan tersebut di jaringan tujuan, dan Anda dapat menukarkannya kembali dengan aset asli Anda kapan saja melalui bridge yang sama.

### Contoh yang dikenal luas

Beberapa contoh bridge yang dikenal luas adalah jembatan resmi yang disediakan oleh jaringan itu sendiri, misalnya jembatan resmi Arbitrum dan jembatan resmi Polygon, serta bridge lintas jaringan seperti Wormhole. Contoh ini hanya ilustrasi, bukan rekomendasi. Selalu periksa sendiri apakah bridge tersebut masih aktif, diaudit, dan sesuai dengan jaringan yang Anda tuju.

### Cara memakai bridge dengan aman

1. Buka situs bridge dari tautan resmi proyek atau jaringan yang bersangkutan, bukan dari hasil pencarian atau tautan yang dikirim orang lain.
2. Periksa jaringan asal dan jaringan tujuan sebelum menghubungkan wallet.
3. Kirim dalam jumlah kecil terlebih dahulu untuk memastikan aset sampai.
4. Periksa alamat kontrak token yang Anda terima di jaringan tujuan, dan bandingkan dengan alamat kontrak resmi.
5. Simpan bukti transaksi, termasuk hash transaksi, sampai aset Anda dipastikan sampai.

### Risiko bridge

- Risiko smart contract. Jika smart contract bridge memiliki celah, dana yang dikunci di dalamnya dapat dicuri. Bridge pernah menjadi target peretasan terbesar dalam sejarah crypto.
- Jaringan yang salah. Jika Anda mengirim ke jaringan yang salah, aset dapat hilang dan tidak dapat dikembalikan.
- Token tidak sampai. Keterlambatan atau kegagalan dapat terjadi jika jaringan tujuan padat atau jika bridge sedang mengalami gangguan. Jangan panik dan jangan mengirim ulang sebelum memeriksa status transaksi di block explorer.
- Token perwakilan yang tidak setara. Token perwakilan yang diterbitkan oleh bridge yang tidak dikenal dapat kehilangan nilainya jika bridge tersebut bermasalah.

## Swap di DEX

### Apa itu DEX dan AMM

DEX adalah Decentralized Exchange, yaitu tempat menukar token tanpa perantara, langsung melalui smart contract. Sebagian besar DEX memakai AMM, yaitu Automated Market Maker. Pada AMM, harga ditentukan oleh rumus yang membandingkan jumlah dua aset di dalam liquidity pool, bukan oleh buku order seperti di bursa terpusat.

Contoh DEX yang dikenal luas adalah Uniswap di jaringan Ethereum dan PancakeSwap di jaringan BNB Chain. Contoh ini hanya ilustrasi, bukan rekomendasi.

### Langkah swap yang benar

1. Buka aplikasi DEX dari situs resminya dan periksa alamat situs dengan teliti.
2. Hubungkan wallet dan pastikan jaringan di wallet sama dengan jaringan DEX.
3. Pilih token yang ingin Anda tukar dan token yang ingin Anda terima.
4. Periksa alamat kontrak token yang Anda terima. Token palsu sering memakai nama dan logo yang sama dengan token asli.
5. Masukkan jumlah, lalu baca detail transaksi sebelum menekan tombol konfirmasi.
6. Setelah transaksi terkirim, periksa hasilnya di block explorer.

### Approve token

Sebelum DEX dapat memindahkan token Anda, Anda harus memberikan izin terlebih dahulu melalui transaksi approve. Izin ini memberi smart contract DEX wewenang untuk memindahkan sejumlah token tertentu dari wallet Anda.

Perhatikan hal berikut:

- Approve hanya untuk jumlah yang Anda perlukan. Beberapa aplikasi menawarkan approve tanpa batas, dan izin seperti itu sebaiknya dihindari.
- Approve adalah transaksi tersendiri yang juga dikenakan gas fee.
- Setelah selesai, Anda dapat memeriksa dan mencabut izin yang tidak terpakai melalui layanan pencabutan approval yang tepercaya.

### Gas fee

Setiap transaksi di DEX dikenakan gas fee yang dibayar dengan coin asli jaringan tersebut, misalnya ETH di Ethereum dan BNB di BNB Chain. Besarannya bervariasi tergantung jaringan dan waktu. Sebelum swap, pastikan saldo coin jaringan Anda cukup untuk membayar gas fee, dan jangan memakai seluruh saldo untuk token yang dibeli.

### Slippage

Slippage adalah selisih antara harga yang Anda lihat saat menekan tombol swap dan harga yang benar-benar Anda dapatkan saat transaksi dieksekusi. Slippage terjadi karena harga dapat berubah dalam hitungan detik, terutama pada token dengan likuiditas tipis.

Anda dapat mengatur toleransi slippage, yaitu selisih maksimum yang masih Anda terima. Toleransi yang terlalu kecil membuat transaksi sering gagal karena harga bergerak sedikit. Toleransi yang terlalu besar membuat Anda dapat menerima harga yang jauh lebih buruk dari yang Anda lihat. Untuk token yang likuid, toleransi kecil biasanya sudah cukup. Untuk token yang tidak likuid, pahami dulu risikonya sebelum menaikkan toleransi.

### Price impact

Price impact adalah perubahan harga yang disebabkan oleh transaksi Anda sendiri. Semakin besar jumlah yang Anda tukar dibandingkan dengan isi liquidity pool, semakin besar price impactnya. Jika price impact yang ditampilkan tinggi, itu tanda bahwa pool tersebut terlalu kecil untuk jumlah yang Anda tukar. Kurangi jumlahnya atau cari pool yang lebih dalam.

### Cara membaca detail transaksi sebelum konfirmasi

Sebelum menekan konfirmasi, baca empat hal ini:

| Hal yang dibaca | Yang perlu diperiksa |
|---|---|
| Token yang diterima | Nama, simbol, dan alamat kontrak sudah benar |
| Jumlah minimum yang diterima | Jumlah ini sudah memperhitungkan slippage yang Anda atur |
| Price impact | Semakin kecil semakin baik, waspada jika angkanya tinggi |
| Gas fee | Saldo coin jaringan Anda cukup untuk membayarnya |

Jika ada satu hal yang tidak Anda pahami atau terlihat tidak wajar, batalkan transaksi dan periksa kembali.

## Add LP, menyediakan likuiditas

### Apa itu liquidity pool dan token LP

Liquidity pool adalah kumpulan dana berisi dua aset yang dipakai oleh DEX untuk melayani pertukaran token. Dana tersebut berasal dari pengguna yang disebut penyedia likuiditas. Sebagai gantinya, penyedia menerima token LP yang menjadi bukti kepemilikan atas bagian dari pool tersebut.

### Cara add LP

1. Pilih pasangan aset yang ingin Anda sediakan, misalnya ETH dan USDC.
2. Masukkan jumlah kedua aset dengan nilai yang setara. Jika harga 1 ETH adalah 3.000 USDC, maka 1 ETH harus dipasangkan dengan 3.000 USDC.
3. Periksa bagian Anda dari pool dan jumlah token LP yang akan Anda terima.
4. Konfirmasi transaksi dan bayar gas fee.
5. Simpan token LP Anda, karena token inilah yang dipakai untuk menarik kembali dana Anda beserta fee yang terkumpul.

### Fee yang didapat

Setiap pertukaran di pool dikenakan fee yang dibagi kepada penyedia likuiditas sesuai dengan bagian mereka di pool. Besaran fee bervariasi tergantung jaringan dan waktu. Fee terkumpul selama dana Anda berada di pool, dan Anda menerimanya saat menarik dana. Fee ini adalah imbalan atas risiko yang Anda ambil, bukan penghasilan yang dijamin.

### Cara remove LP

1. Buka halaman pool tempat Anda menyediakan likuiditas.
2. Pilih jumlah token LP yang ingin Anda tarik.
3. Periksa jumlah kedua aset yang akan Anda terima kembali.
4. Konfirmasi transaksi dan bayar gas fee.

Jumlah aset yang Anda terima kembali tidak selalu sama dengan jumlah awal, karena harga kedua aset dapat berubah selama dana Anda berada di pool.

### Impermanent loss

Impermanent loss adalah kerugian yang terjadi ketika harga kedua aset di dalam pool berubah tidak seimbang dibandingkan dengan harga saat Anda memasukkan dana. Kerugian ini disebut impermanent karena dapat mengecil atau hilang jika harga kembali ke posisi semula sebelum Anda menarik dana.

Contoh sederhana sebagai ilustrasi:

- Anda memasukkan 1 ETH dan 3.000 USDC saat harga 1 ETH adalah 3.000 USDC. Total nilai awal Anda adalah 6.000 USDC.
- Kemudian harga ETH naik menjadi 6.000 USDC.
- Jika Anda hanya menyimpan aset tersebut tanpa memasukkannya ke pool, nilainya menjadi 9.000 USDC, yaitu 1 ETH senilai 6.000 USDC ditambah 3.000 USDC.
- Di dalam pool, perbandingan jumlah kedua aset berubah mengikuti harga. Nilai bagian Anda di pool menjadi sekitar 8.485 USDC.
- Selisihnya sekitar 515 USDC, atau sekitar 5,7 persen dari nilai simpanan Anda. Itulah impermanent loss, dan angka ini belum memperhitungkan fee yang Anda terima dari pool.

Fee yang terkumpul selama dana Anda berada di pool dapat menutupi sebagian atau seluruh impermanent loss, tetapi tidak ada jaminan. Karena itu, menyediakan likuiditas untuk pasangan aset yang harganya bergerak berlawanan atau sangat fluktuatif membawa risiko yang lebih besar.

## Staking dan farming, konsep lanjutannya

### Staking

Staking adalah mengunci aset untuk mendukung keamanan atau operasional suatu jaringan atau protokol, dan sebagai imbalannya Anda menerima imbalan. Besaran imbalan bervariasi tergantung jaringan dan waktu. Aset yang di-stake biasanya tidak dapat langsung dipakai sampai periode penguncian selesai.

### Farming

Farming adalah menempatkan token LP atau token lain ke dalam sebuah protokol untuk mendapatkan imbalan tambahan, biasanya berupa token proyek tersebut. Farming sering kali memakai token LP yang Anda terima dari add LP, sehingga farming adalah langkah lanjutan setelah menyediakan likuiditas.

### Perbedaan dengan add LP

| Kegiatan | Yang Anda lakukan | Yang Anda terima | Risiko utama |
|---|---|---|---|
| Add LP | Menyediakan dua aset ke pool | Fee dari pertukaran | Impermanent loss |
| Staking | Mengunci satu aset | Imbalan dari protokol atau jaringan | Aset terkunci, harga aset turun |
| Farming | Menempatkan token LP atau token lain | Imbalan tambahan berupa token | Impermanent loss, token imbalan turun nilainya |

Ketiga kegiatan ini dapat digabungkan, tetapi setiap lapisan tambahan juga menambah risiko. Pahami setiap lapisan sebelum menggabungkannya.

## Checklist keamanan penutup

Periksa daftar ini sebelum melakukan transaksi DeFi apa pun:

1. Alamat kontrak token sudah Anda periksa dari sumber resmi, yaitu situs resmi proyek, dokumentasi resminya, atau block explorer yang mencantumkan label resmi.
2. Token yang Anda terima adalah token asli, bukan token palsu dengan nama dan logo yang sama.
3. Tautan situs yang Anda buka adalah situs resmi, bukan tautan dari pesan pribadi, iklan, atau hasil pencarian yang tidak dikenal.
4. Jaringan di wallet Anda sudah benar sebelum Anda mengirim aset apa pun.
5. Approval token Anda batasi hanya untuk jumlah yang diperlukan, dan cabut izin yang sudah tidak terpakai.
6. Anda tidak pernah membagikan seed phrase atau private key kepada siapa pun, termasuk kepada pihak yang mengaku sebagai dukungan pelanggan.
7. Anda sudah memahami jumlah, fee, dan risiko transaksi sebelum menekan tombol konfirmasi.

Aturan lengkap tentang keamanan wallet dan verifikasi kontrak ada di [04 Keamanan](04-keamanan.md).

## Rangkuman

DeFi memberi Anda akses langsung ke layanan keuangan melalui smart contract, tetapi setiap layanan membawa risikonya sendiri. Bridge memindahkan aset antar jaringan dan membutuhkan ketelitian dalam memilih jaringan serta memeriksa alamat kontrak. Bridge berbeda dengan swap: bridge memindahkan aset antar jaringan, sedangkan swap menukar satu token dengan token lain di dalam jaringan yang sama. Swap di DEX membutuhkan pemahaman tentang approve, gas fee, slippage, dan price impact. Add LP memberi Anda bagian dari fee pertukaran, tetapi juga membawa risiko impermanent loss. Staking dan farming adalah langkah lanjutan yang menambah imbalan sekaligus menambah risiko. Pahami konsepnya terlebih dahulu, mulai dengan jumlah kecil, dan jangan pernah memakai uang yang tidak sanggup Anda kehilangan.

## Sumber

- Dokumentasi Uniswap: https://docs.uniswap.org
- Dokumentasi PancakeSwap: https://docs.pancakeswap.finance
- Dokumentasi Wormhole: https://docs.wormhole.com
- Penjelasan tentang impermanent loss dan AMM dapat dibaca pada dokumentasi DEX yang Anda pakai

[Kembali ke daftar isi](README.md)
