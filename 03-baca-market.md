# 03 Cara Baca Market

## Mengapa membaca market terlebih dahulu sebelum bertindak

Harga crypto bergerak cepat dan sering digerakkan oleh berita. Sebelum membeli, menjual, atau mengikuti sesuatu, periksa terlebih dahulu kondisi marketnya. Panduan ini menggunakan data dari repo pendamping saya, https://github.com/Ferdiannsy33-pixel/crypto-market-news, yang diperbarui secara otomatis dari sumber publik tanpa API key.

## Harga koin

Harga yang dipantau repo tersebut adalah 7 koin: Bitcoin (BTC), Ethereum (ETH), Solana (SOL), BNB (BNB), XRP (XRP), Dogecoin (DOGE), dan Cardano (ADA). Harga diambil dari CoinGecko dan diperbarui setiap 30 menit.

Yang Anda lihat pada setiap baris: harga dalam dolar dan perubahan 24 jam dalam persen. Perubahan positif berarti harga naik dibandingkan 24 jam lalu, sedangkan perubahan negatif berarti turun. Harga 30 menit lalu belum tentu sama dengan harga sekarang, jadi selalu periksa jam update yang tertulis.

## Total market cap dan dominasi Bitcoin

Total market cap adalah jumlah nilai semua koin yang dipantau (top 100 berdasarkan market cap). Angka ini memberikan gambaran besar kecilnya pasar crypto secara keseluruhan.

Dominasi Bitcoin (BTC dominance) adalah porsi market cap Bitcoin dibandingkan total market cap, dalam persen. Jika dominasi naik, artinya Bitcoin menguat relatif terhadap koin lain. Jika dominasi turun, artinya koin lain secara gabungan menguat relatif terhadap Bitcoin. Ini hanya satu indikator, jangan digunakan sendirian untuk memutuskan apa pun.

## Fear and Greed Index

Fear and Greed Index mengukur sentimen pasar dalam skala 0 sampai 100, diambil dari alternative.me. Nilainya dikelompokkan menjadi label: Extreme Fear, Fear, Neutral, Greed, dan Extreme Greed.

- Nilai rendah berarti pasar sedang takut, biasanya setelah harga turun tajam.
- Nilai tinggi berarti pasar sedang serakah, biasanya setelah harga naik terus.

Indeks ini bukan sinyal beli atau jual. Pasar dapat tetap takut padahal harga sudah mulai naik, dan dapat tetap serakah padahal harga sudah mulai turun. Gunakan sebagai konteks, bukan sebagai perintah.

## Top gainers dan top losers

Tabel ini menampilkan 5 koin top 100 yang paling naik dan 5 yang paling turun dalam 24 jam, lengkap dengan harga dan persentasenya.

Koin yang naik 20 persen dalam sehari belum tentu bagus, dan koin yang turun 17 persen belum tentu jelek. Periksa terlebih dahulu mengapa koin tersebut bergerak: ada berita, ada unlock token, atau hanya pergerakan kecil pada koin yang likuiditasnya tipis. Koin dengan likuiditas tipis dapat bergerak besar hanya karena ada sedikit transaksi.

## Trending

Daftar trending dari CoinGecko menunjukkan koin yang paling banyak dicari orang. Koin yang trending biasanya sedang ramai dibahas, entah karena berita bagus atau berita buruk. Trending bukan rekomendasi, hanya informasi bahwa koin tersebut sedang diperhatikan pasar.

## Berita

Berita diambil dari RSS CoinDesk, Cointelegraph, Decrypt, The Block, dan Bitcoin Magazine, diperbarui setiap 3 jam. Di repo hanya disimpan judul, deskripsi singkat, dan link ke artikel aslinya. Artikel lengkap tetap dibaca di situs penerbitnya.

Membaca judul saja tidak cukup. Buka artikelnya, periksa tanggalnya, dan periksa apakah sumbernya penerbit yang sama atau hanya kutipan dari tempat lain.

## Cara pakai repo crypto-market-news

| Yang Anda perlukan | Caranya |
|---|---|
| Melihat harga dan berita terbaru | Buka https://ferdiannsy33-pixel.github.io/crypto-market-news/ |
| Menggunakan datanya dalam script atau aplikasi | Ambil `latest.json` mentah dari https://raw.githubusercontent.com/Ferdiannsy33-pixel/crypto-market-news/main/latest.json |
| Membaca rekap harian | Buka folder `digests/` di repo, satu file per tanggal |

Jadwal update: harga setiap 30 menit, berita setiap 3 jam. Jika data terlihat terlambat, periksa jam "Last updated" yang tertulis di atas halaman.

## Contoh snapshot

Ini contoh isi repo pada 9 Des 2026, 10:14 WIB. Ini bukan harga sekarang, hanya contoh cara membacanya:

| Koin | Harga (USD) | 24 jam |
|---|---|---|
| Bitcoin (BTC) | $47.012,00 | naik 0,70 persen |
| Ethereum (ETH) | $1.413,82 | turun 1,03 persen |
| Solana (SOL) | $59,13 | turun 0,35 persen |

Fear and Greed Index saat itu: 5 (Extreme Fear). Total market cap: sekitar $1,747 triliun. Dominasi Bitcoin: 54,1 persen.

Pembacaan dari snapshot tersebut: pasar sedang sangat takut, Bitcoin relatif kuat dibandingkan koin lain, dan sebagian besar koin besar turun tipis dalam 24 jam. Itu konteks, bukan kesimpulan untuk membeli atau menjual.

## Rangkuman

Membaca market berarti membaca beberapa hal secara bersamaan: harga, market cap, dominasi, sentimen, dan berita. Satu indikator saja tidak cukup, dan data yang terlambat dapat membuat kesimpulan Anda salah. Jika ragu, periksa sumber aslinya secara langsung.

## Sumber

- Repo: https://github.com/Ferdiannsy33-pixel/crypto-market-news
- Harga dan trending: CoinGecko (https://www.coingecko.com)
- Fear and Greed: alternative.me (https://alternative.me/crypto/fear-and-greed-index/)
- Berita: CoinDesk, Cointelegraph, Decrypt, The Block, Bitcoin Magazine

[Kembali ke daftar isi](README.md)
