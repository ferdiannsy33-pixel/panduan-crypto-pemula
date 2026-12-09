# 03 Cara Baca Market

## Kenapa baca market dulu sebelum bertindak

Harga crypto bergerak cepat dan sering digerakin berita. Sebelum beli, jual, atau ikut sesuatu, cek dulu kondisi marketnya. Panduan ini pakai data dari repo pendamping gua, https://github.com/Ferdiannsy33-pixel/crypto-market-news, yang update otomatis dari sumber publik tanpa API key.

## Harga koin

Harga yang dipantau repo itu 7 koin: Bitcoin (BTC), Ethereum (ETH), Solana (SOL), BNB (BNB), XRP (XRP), Dogecoin (DOGE), dan Cardano (ADA). Harga diambil dari CoinGecko dan update tiap 30 menit.

Yang lu liat di tiap baris: harga dalam dolar dan perubahan 24 jam dalam persen. Perubahan positif berarti harga naik dibanding 24 jam lalu, negatif berarti turun. Harga 30 menit lalu belum tentu sama dengan harga sekarang, jadi selalu cek jam update yang tertulis.

## Total market cap dan dominasi Bitcoin

Total market cap adalah jumlah nilai semua koin yang dipantau (top 100 berdasarkan market cap). Angka ini ngasih gambaran besar kecilnya pasar crypto secara keseluruhan.

Dominasi Bitcoin (BTC dominance) adalah porsi market cap Bitcoin dibanding total market cap, dalam persen. Kalau dominasi naik, artinya Bitcoin menguat relatif terhadap koin lain. Kalau dominasi turun, artinya koin lain secara gabungan menguat relatif terhadap Bitcoin. Ini cuma satu indikator, jangan dipakai sendirian buat mutusin apa pun.

## Fear and Greed Index

Fear and Greed Index ngukur sentimen pasar dalam skala 0 sampai 100, diambil dari alternative.me. Nilainya dikelompokin jadi label: Extreme Fear, Fear, Neutral, Greed, dan Extreme Greed.

- Nilai rendah berarti pasar lagi takut, biasanya setelah harga turun tajam.
- Nilai tinggi berarti pasar lagi serakah, biasanya setelah harga naik terus.

Indeks ini bukan sinyal beli atau jual. Pasar bisa tetap takut padahal harga sudah mulai naik, dan bisa tetap serakah padahal harga sudah mulai turun. Pakai sebagai konteks, bukan sebagai perintah.

## Top gainers dan top losers

Tabel ini nampilin 5 koin top 100 yang paling naik dan 5 yang paling turun dalam 24 jam, lengkap dengan harga dan persentasenya.

Koin yang naik 20 persen dalam sehari belum tentu bagus, dan koin yang turun 17 persen belum tentu jelek. Cek dulu kenapa dia bergerak: ada berita, ada unlock token, atau cuma gerak kecil di koin yang likuiditasnya tipis. Koin dengan likuiditas tipis bisa bergerak besar cuma karena ada sedikit transaksi.

## Trending

Daftar trending dari CoinGecko nunjukin koin yang paling banyak dicari orang. Koin yang trending biasanya lagi rame dibahas, entah karena berita bagus atau berita jelek. Trending bukan rekomendasi, cuma info kalau koin itu lagi diperhatiin pasar.

## Berita

Berita diambil dari RSS CoinDesk, Cointelegraph, Decrypt, The Block, dan Bitcoin Magazine, update tiap 3 jam. Di repo cuma disimpan judul, deskripsi singkat, dan link ke artikel aslinya. Artikel lengkap tetap dibaca di situs penerbitnya.

Baca judul saja tidak cukup. Buka artikelnya, cek tanggalnya, dan cek apakah sumbernya penerbit yang sama atau cuma kutipan dari tempat lain.

## Cara pakai repo crypto-market-news

| Yang lu mau | Caranya |
|---|---|
| Lihat harga dan berita terbaru | Buka https://ferdiannsy33-pixel.github.io/crypto-market-news/ |
| Pakai datanya di script atau aplikasi | Ambil `latest.json` mentah dari https://raw.githubusercontent.com/Ferdiannsy33-pixel/crypto-market-news/main/latest.json |
| Baca rekap harian | Buka folder `digests/` di repo, satu file per tanggal |

Jadwal update: harga tiap 30 menit, berita tiap 3 jam. Kalau data kelihatan telat, cek jam "Last updated" yang tertulis di atas halaman.

## Contoh snapshot

Ini contoh isi repo pada 9 Des 2026, 10:14 WIB. Bukan harga sekarang, cuma contoh cara bacanya:

| Koin | Harga (USD) | 24 jam |
|---|---|---|
| Bitcoin (BTC) | $47.012,00 | naik 0,70 persen |
| Ethereum (ETH) | $1.413,82 | turun 1,03 persen |
| Solana (SOL) | $59,13 | turun 0,35 persen |

Fear and Greed Index saat itu: 5 (Extreme Fear). Total market cap: sekitar $1,747 triliun. Dominasi Bitcoin: 54,1 persen.

Bacaan dari snapshot itu: pasar lagi takut berat, Bitcoin relatif kuat dibanding koin lain, dan sebagian besar koin besar turun tipis dalam 24 jam. Itu konteks, bukan kesimpulan buat beli atau jual.

## Rangkuman

Baca market itu baca beberapa hal bareng bareng: harga, market cap, dominasi, sentimen, dan berita. Satu indikator saja tidak cukup, dan data yang telat bisa bikin kesimpulan lu salah. Kalau ragu, cek sumber aslinya langsung.

## Sumber

- Repo: https://github.com/Ferdiannsy33-pixel/crypto-market-news
- Harga dan trending: CoinGecko (https://www.coingecko.com)
- Fear and Greed: alternative.me (https://alternative.me/crypto/fear-and-greed-index/)
- Berita: CoinDesk, Cointelegraph, Decrypt, The Block, Bitcoin Magazine

[Balik ke daftar isi](README.md)
