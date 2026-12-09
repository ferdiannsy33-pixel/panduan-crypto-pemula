# 04 Keamanan

## Kenapa file ini harus dibaca dulu

Di crypto, kesalahan kecil bisa bikin aset lu hilang permanen dan tidak bisa dibalikin. Tidak ada bank yang bisa batalin transaksi, tidak ada customer service yang bisa balikin dana yang sudah dikirim ke alamat yang salah atau ke kontrak penipu. Aturan di bawah ini adalah aturan yang gua pegang sendiri tiap hari.

## Seed phrase dan private key

Seed phrase dan private key adalah kunci penuh ke wallet lu. Siapa pun yang pegang kunci itu bisa ngambil semua aset di wallet itu.

- Jangan pernah kirim seed phrase atau private key ke siapa pun, lewat chat, email, formulir, atau situs apa pun.
- Jangan pernah ketik seed phrase di situs yang tidak lu buka sendiri dari alamat resmi.
- Jangan foto seed phrase dan jangan simpan di catatan HP, cloud, atau screenshot. Simpan di kertas dan taruh di tempat aman.
- Tim proyek asli, admin grup, dan support resmi tidak pernah minta seed phrase atau private key. Yang minta itu penipu, tanpa kecuali.
- Agent atau AI apa pun tidak butuh seed phrase lu. Kalau ada yang minta, tolak.

## Satu wallet buat semua garapan

Gua pakai satu wallet yang sama buat semua testnet dan garapan, dan tidak bikin wallet baru tiap ada garapan baru. Alasannya sederhana: makin banyak wallet, makin banyak kunci yang harus dijaga, dan makin besar peluang salah satu bocor atau hilang.

Catatan: aturan ini buat garapan testnet. Trac adalah pengecualian yang memang diminta aplikasinya: wallet Trac dibuat terpisah oleh aplikasi itu sendiri, dan backupnya diamankan pakai passphrase lu sendiri.

## Verifikasi kontrak sebelum interact

Sebelum kirim transaksi ke kontrak apa pun, cek dulu kontraknya dari dokumen resmi proyek itu.

- Cari alamat kontrak di situs atau docs resmi proyek, bukan dari chat, komentar, atau hasil pencarian acak.
- Kalau kontraknya belum terverifikasi di explorer seperti Sourcify atau BscScan, jangan anggap aman. Contoh nyata: kontrak check-in DI belum terverifikasi di Sourcify, jadi gua cek ABI-nya dari JavaScript situsnya langsung sebelum interact.
- Kalau alamat kontrak di situs beda dengan yang disebar di grup, percaya yang di situs resmi dan tanya dulu sebelum lanjut.

## Connect wallet dan approve transaksi

Connect wallet itu memberi situs akses buat lihat alamat lu dan minta persetujuan transaksi. Itu bukan hal sepele.

- Jangan connect wallet ke situs yang belum lu verifikasi. Contoh: situs gacha yang kontraknya belum terverifikasi independen, gua tidak connect sebelum verifikasinya jelas.
- Baca dulu apa yang lu approve sebelum klik. Kalau tulisannya minta akses tanpa batas ke token lu, jangan disetujui kecuali lu paham betul risikonya. Biasakan approve jumlah yang pas, bukan tanpa batas.
- Kalau situs minta approve padahal lu cuma mau baca info, itu tanda yang tidak beres. Situs yang bener tidak butuh approve cuma buat nampilin data.
- Setelah selesai di situs yang tidak dikenal, cabut koneksinya dari pengaturan wallet lu.

## Berhenti kalau ada tanda bahaya

Kalau lu kena rate limit (429), akses ditolak (403), atau ada peringatan keamanan, berhenti di langkah itu juga. Jangan diulang ulang, jangan cari jalan memutar, dan jangan pakai akun atau IP lain buat maksa masuk. Batasan itu ada buat lindungin akun lu.

Hal yang sama berlaku buat bounty dan testnet: jangan pernah test pakai dana, akun, atau data orang lain. Pakai akun dan dana lu sendiri, atau data sintetis kalau programnya mengizinkan.

## KYC cuma saat payout

KYC itu verifikasi identitas. Aturan gua: KYC cuma dilakukan saat payout, bukan di awal. Program yang minta KYC di awal buat sesuatu yang katanya gratis itu patut dicurigai, dan program berbayar yang minta lu setor dana dulu sebelum ada bukti apa pun juga sama.

## Testnet bukan duit beneran

Token testnet, poin quest, dan hadiah beta bukan uang. Jangan pernah kirim duit asli ke proyek testnet, dan jangan pernah hitung poin atau hadiah beta sebagai penghasilan. Pursuit contohnya: hadiahnya testnet dollars, penarikannya belum didanai, dan mainnetnya baru ditargetkan Sep 2027.

## Checklist sebelum klik apa pun

| Cek | Caranya |
|---|---|
| Situsnya resmi | Ketik alamatnya sendiri atau dari docs resmi, jangan dari link chat |
| Kontraknya terverifikasi | Cek di explorer, bandingkan dengan docs resmi |
| Transaksinya jelas | Baca apa yang diapprove, jumlahnya, dan ke alamat mana |
| Kuncinya aman | Seed dan private key tidak pernah keluar dari tangan lu |
| Ada yang minta seed | Berhenti, itu penipu |

## Rangkuman

Keamanan di crypto itu kebiasaan, bukan sekali setting. Jaga kunci lu, verifikasi sebelum percaya, baca sebelum approve, dan berhenti kalau ada yang terasa aneh. Aset yang hilang karena ceroboh tidak bisa dibalikin.

[Balik ke daftar isi](README.md)
