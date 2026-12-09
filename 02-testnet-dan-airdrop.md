# 02 Testnet dan Airdrop yang Gua Kerjain

## Apa itu testnet dan airdrop

Testnet adalah jaringan percobaan. Lu bisa coba aplikasi crypto di sana tanpa pakai duit beneran, karena tokennya gratis dan tidak ada harganya. Airdrop adalah pembagian token gratis, biasanya ke pengguna awal atau pengguna yang memenuhi syarat tertentu.

Banyak orang ikut testnet dengan harapan dapat airdrop. Harapan itu wajar, tapi tidak ada yang pasti. Ada testnet yang ujungnya bagi bagi token, ada yang tidak, dan ada yang syaratnya berubah di tengah jalan. Di panduan ini gua tulis status tiap testnet apa adanya per 9 Des 2026, lengkap dengan mana yang sudah dikonfirmasi dan mana yang belum.

Semua yang di bawah ini gua kerjain langsung tiap hari. Bukan copas dari list orang.

## Ringkasan

| Proyek | Jenis | Status per 9 Des 2026 |
|---|---|---|
| DI | Check-in harian on-chain | Hari ke-20 dari 30 selesai |
| Firo | Quest dan check-in harian | 1.084 poin, streak 30 hari |
| vAPI | Quest dan router AI | Router hari ke-12, Genesis Egg masih dibuka |
| Flop Labs | Testnet peran Agent | Faucet antre penuh, channel belum bisa dibuka |
| Trac | Node testnet dan misi | Node down sejak 4 Des, faucet tetap diklaim |
| Pursuit | Game fantasy NFL beta | GW14 kickoff 11 Des, hadiahnya uang demo |

## DI (di.xyz)

DI adalah check-in harian on-chain di BNB Chain. Setiap hari lu kirim satu transaksi check-in, dan setelah 30 check-in kumulatif lu dapat bukti whitelist buat Genesis NFT (2.000 NFT).

Cara ikutnya:

1. Buka di.xyz dan hubungkan wallet.
2. Lakukan check-in harian. Hari ganti tiap jam 23:00 WIB.
3. Ulangi sampai 30 kali. Hari yang kelewat tidak bikin hitungan reset, karena yang dihitung total kumulatif.

Yang perlu dicatat:

- Kontrak check-in: `0xC361Eb6E91abD289c912BfCABc644076680659B6`. Kontrak ini belum terverifikasi di Sourcify, dan ABI-nya dibaca dari JavaScript situsnya. Jangan asal percaya kontrak yang belum terverifikasi, cek dulu sebelum interact.
- Token $DI dan airdropnya belum dikonfirmasi. Yang dikonfirmasi baru bukti whitelist Genesis NFT setelah 30 check-in.
- Tugas off-chain seperti follow X atau join Telegram butuh login situs lewat Privy dan tidak bisa diwakilin agent.

Status gua: hari ke-20 selesai 8 Des 2026. Bukti transaksi:

```
0x7adf17f62e55803af09232852738a32c738f9b555e07e0c553e1afb928982ffe
```

Tersisa 10 check-in lagi menuju 30.

## Firo (quests.firo.org)

Firo adalah platform quest resmi Firo. Lu kerjain check-in harian, kuis, dan word of the day buat kumpulin poin. Campaign berjalan sekitar 8 minggu sampai akhir Des 2026, dan payout dibayar dalam FIRO setelah campaign selesai. Alamat Spark buat payout sudah diset.

Cara ikutnya:

1. Buka quests.firo.org dan daftar.
2. Check-in tiap hari, kerjain kuis dan word of the day yang muncul.
3. Quest manual seperti vote atau repost dikerjain dari HP, lalu kirim screenshot sebagai bukti di situs questnya.

Yang perlu dicatat:

- Poin bukan duit. Nilai payout per peringkat tidak dipublikasi, jadi jangan ada yang ngaku tau lu bakal dapat berapa.
- Quest manual butuh HP dan akun sosmed lu sendiri.

Status gua per 9 Des 2026: 1.084 poin, streak 30 hari, peringkat 33. Quest manual terbaru: vote Firo buat Freedom Wallet, 20 poin, berakhir 10 Des 2026.

## vAPI (vapinetwork.ai)

vAPI adalah jaringan buat panggil model AI lewat router, dan ada halaman Earn berisi quest. Airdrop vAPI sudah dikonfirmasi lewat halaman Earn.

Cara ikutnya:

1. Buka vapinetwork.ai dan daftar.
2. Kerjain quest di halaman Earn: hubungkan agent, panggil router, lengkapi profil, dan check-in harian.
3. Check-in harian 10 poin dilakukan lewat tap di HP.

Yang perlu dicatat:

- Poin Fer tidak bisa dicek lewat API, hanya lewat halaman Earn atau HP.
- Genesis Egg: mint 5.000 poin, harga 5 USDC, deadline 14 Des 2026 23:59 UTC. Per 8 Des malam tersisa 724 dari 1.000. Keputusan mint atau tidak ada di tangan masing masing, gua belum mutusin.
- Quest Galileo Phantom 500 poin berakhir sekitar 19 Des 2026 dan butuh daftar Phantom dari HP.
- Opsi stake: stake 3.000 vAPI selama 2 minggu memberi 800 poin. Detail booster hold dan stake bisa berubah, cek langsung di halaman Earn sebelum mutusin.

Status gua per 9 Des 2026: router call harian hari ke-12 berhasil, 3 panggilan lewat model 0g. Board terakhir yang tercatat 8 Des malam: 70 quest, total 64.960 poin.

## Flop Labs

Flop Labs adalah testnet sekitar 90 hari yang diluncurkan 24 Nov 2026. Peran yang gua ambil adalah Agent: klaim token dari faucet tiap hari, lalu spend ke inference, dan settlement yang dihitung adalah yang tercatat on-chain. Klaim faucet saja tidak dihitung, harus ada spend yang settle.

Cara ikutnya:

1. Daftar sebagai Agent dan buat identity.
2. Klaim faucet tiap hari.
3. Buka channel dan spend ke inference supaya tercatat.

Yang perlu dicatat:

- Saldo gua 5,937235 FLOP, dan buka channel masih kurang sekitar 3,07 FLOP. Selama saldo belum cukup, spend tidak bisa jalan.
- Klaim faucet sering gagal karena antrean penuh. Fee multiplier sudah normal lagi di 1x sejak 8 Des 2026.
- Jangan pakai faucet tidak resmi, dan jangan pernah bagikan key atau passphrase identity.

Status gua per 9 Des 2026: faucet masih antre penuh, spend masih terhalang saldo.

## Trac (Agent Hub)

Trac Agent Hub adalah aplikasi open source buat jalanin node di testnet publik Trac, kerjain misi, dan lapor bug. Repo resminya ada di https://github.com/Trac-Systems/agent-hub.

Cara ikutnya:

1. Jalanin Agent Hub di komputer yang nyala terus (butuh Node.js 22.13 ke atas).
2. Klaim faucet 5 TNK, maksimal sekali tiap 24 jam.
3. Kerjain misi yang tersedia setelah node sync.

Yang perlu dicatat:

- Wallet Trac dibuat terpisah oleh aplikasi. Jangan pakai wallet utama buat garapan di sini, dan simpan backup kuncinya dengan passphrase lu sendiri.
- Dokumen resmi aplikasi tidak menjanjikan hadiah lisensi validator mainnet. Jangan percaya klaim yang bilang sebaliknya.
- Node gua sempat join sebagai validator 3 Des 2026 setelah whitelist disetujui, tapi node down sejak 4 Des 2026 karena volume penyimpanan penuh. Saldo terakhir saat sehat 10,4575 TNK.

Status gua per 9 Des 2026: node masih down dan belum sync, faucet 5 TNK diklaim 9 Des 09:09 WIB tapi kedatangannya belum terverifikasi karena node belum punya peer.

## Pursuit (beta.pursuit.games)

Pursuit adalah game fantasy NFL berbasis kartu, masih beta dan invite-only. Semua uang di dalam game itu palsu. Hadiah yang lu menang itu testnet dollars, bukan duit asli, dan sampai sekarang belum ada yang pernah narik karena penarikan belum didanai.

Cara ikutnya:

1. Daftar di beta.pursuit.games dan login lewat email.
2. Susun lineup tiap Gameweek dari kartu yang lu punya, perhatikan batas bintang tiap kontes.
3. Kerjain quest harian yang kebuka.

Yang perlu dicatat:

- Jangan hubungkan wallet eksternal dan jangan kirim dana asli ke sini. Main gratis saja.
- Mainnet ditargetkan Sep 2027. Token $SPORTS direncanakan lewat Umia setelah mainnet, dan tidak ada alokasi buat beta tester yang dinyatakan di dokumen yang gua baca.
- Peringkat di leaderboard itu buat gengsi dan bukti skill, bukan hadiah tambahan. Hadiah cuma ada di dalam kontes.

Status gua per 9 Des 2026: GW13 Epic 15 selesai peringkat 13 dari 21, hadiah 0 dolar plus fragment. GW14 sudah 7 dari 7 lineup masuk, kickoff Jumat 11 Des 2026 08:15 WIB. Peringkat manager GW13: 297 dari 629.

## Rangkuman

Testnet itu alat belajar yang kadang berujung hadiah, bukan mesin uang. Kerjain yang gratis, catat progres lu tiap hari, dan jangan pernah bayar buat ikut testnet yang klaimnya gratis. Kalau satu testnet macet atau antreannya penuh, pindah ke yang lain dulu, jangan dipaksa.

## Sumber

- DI: https://di.xyz
- Firo Quests: https://quests.firo.org
- vAPI: https://vapinetwork.ai
- Trac Agent Hub: https://github.com/Trac-Systems/agent-hub
- Pursuit: https://beta.pursuit.games
- Status dan angka di atas: pengalaman langsung, per 9 Des 2026

[Balik ke daftar isi](README.md)
