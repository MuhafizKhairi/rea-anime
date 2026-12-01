# 06 — Game & Gacha: ADA — Mekanisme Lengkap — Wibuku 1.4.9

> **Jawaban singkat: YA, ADA — dan ini salah satu sistem terbesar di aplikasi.**
> Bukan sekadar tambahan: 61 dari 275 kelas aplikasi (22%) adalah model clan,
> ditambah model gacha (6), charisma (8), dan home/top-giver (5).
> Semua bukti di bawah berasal dari nama kelas, field, fragment, layout, dan
> string resource APK — bukan dari menjalankan aplikasi.

## 6.1 Bukti pencarian yang dilakukan

Pencarian yang membuktikan keberadaan (bukan ketiadaan):

1. `search-android-classes "wibuku.app.wibuku"` → 61 kelas `model.clan.*`,
   6 kelas `model.gacha.*`, 8 kelas `model.charisma.*`.
2. `inspect-android-class MyAppConfig` → field `enable_gacha`,
   `gacha_cost`, `gacha_duplicate_refund_pct`, `gacha_min_version_code`,
   `gacha_coming_soon`, `enable_wibufish`, `enable_wibuzoo`,
   `wibufish_coming_soon`, `wibuzoo_coming_soon`, `max_energy`,
   `energy_per_episode`, `energy_recharge_amount`.
3. Layout: `fragment_clan_gacha.xml`, `fragment_gacha.xml`,
   `fragment_gacha_catalog.xml`, `clan_gacha_sheet_preview.xml`,
   `bottomsheet_clan_gacha_history.xml`, `fragment_wibufish.xml`,
   `fragment_wibuzoo.xml`, `fragment_minigame.xml`, `clan_hall_player_view.xml`.
4. Fragment: `ClanGachaFragment`, `GachaFragment`, `GachaCatalogFragment`,
   `MiniGameFragment`, `WibuFishFragment`, `WibuZooFragment`.
5. Strings: puluhan string `clan_gacha_*`, `clan_donate_*`, `charisma_*`,
   `clan_create_wallet` ("Wibugem kamu"), `clan_donate_wallet` ("WibuGem kamu").
6. Deep link + domain `fish.wibuku.app` untuk WibuFish.
7. Remote config `home_clan_page`, `home_charisma_page`.

## 6.2 Mata uang & sumber daya

| Nama | Bukti | Fungsi |
|---|---|---|
| **WibuGem** (gem) | `clan_create_wallet`, `clan_donate_wallet`, "Donasi %1$s gem" | Mata uang utama clan: dipakai donasi & gacha |
| **EXP Clan** | `clan_donate_exp_clan`, "Gem kamu jadi EXP clan dan EXP grade" | Donasi gem → EXP clan (naik level clan) |
| **EXP Grade / Grade** | `clan_donate_exp_grade`, "Naik grade! Berikutnya Grade %1$s", `clan_donate_grade_max` ("Grade tertinggi") | Level personal member di dalam clan |
| **Energi** | `max_energy`, `energy_per_episode`, `energy_recharge_amount` | Menonton episode memakai energi; ada isi ulang berkala |
| **Essence** | `EssenceBuyRequest/Output` | Item/bahan yang bisa dibeli (kemungkinan untuk gacha/craft) |
| **Charisma (Love)** | `charisma_*`, "Setiap Love yang diterima = 1 Charisma" | Poin popularitas antar pengguna |
| **XP harian** | `exp_per_day_gift` | EXP dari gift harian |

## 6.3 Clan — sistem sosial inti

### 6.3.1 Struktur

- Model: `Clan` (nama, deskripsi, badge, banner, warna, level, kapasitas),
  `ClanMember`, `ClanRole`, `ClanMembership`, `ClanMembersPage`,
  `ClanMemberDir`, `ClanMemberFilter/Sort`.
- Pembuatan clan: `ClanCreateFragment`, `ClanCreateConfig`, `CreateClanRequest/
  Response`, `ClanStaticConfig` (aturan server: level minimum, biaya, dsb.).
- Pencarian & gabung: `ClanSearchFragment`, `SearchClansResponse`,
  `SubmitJoinResult`, `RecruitmentRequest`, `ClanJoinRequest`, `RequestsList`,
  `DecideRequest` (terima/tolak), `ClanInvite`, `InviteSendRequest`,
  `ClanInviteAcceptedMessageData`.
- Aturan gabung: terbuka (siapa pun yang cukup level langsung masuk) atau
  tertutup (hanya lewat undangan) — string `clan_create_rule_open_desc` /
  `clan_create_rule_closed_desc`.
- Identitas clan: `ClanIdentityFragment`, `ClanIdentityState/Field/Availability/
  ChangeResult` — ganti nama (ditinjau admin tapi langsung dipakai),
  badge, banner, warna (`ClanBadge`, `ClanBanner`, `ClanColor`, `ClanOwnedBanner`,
  `ClanOwnedColor`, `OwnedItems`, `EquipRequest`).
- Aktivitas: `ClanActivityFragment`, `ClanActivityPage/Row/Category/Action/User`,
  buletin clan (`bottomsheet_clan_bulletin`, "Wajib donasi 500 gem tiap hari"
  sebagai contoh aturan).
- Manajemen: `ClanRoleInfoFragment`, `ChangeRoleRequest`, `TransferRequest` /
  `TransferCandidatesResponse` (transfer kepemimpinan), `ClanManage` bottom sheet.
- Privasi member: "Hanya sebagian anggota yang ditampilkan. Daftar lengkap,
  pencarian, dan urutan anggota bersifat privat untuk anggota clan ini."

### 6.3.2 Role

- Role: **Leader** dan **Vice Leader** (dan member biasa).
- Hanya Leader & Vice Leader yang bisa memakai treasury clan untuk gacha
  (string `clan_gacha_locked_title/body`).
- `ClanRole` + `ChangeRoleRequest` untuk mengatur peran.

### 6.3.3 Treasury & donasi

- `TreasuryInfo`, `DonationInfo`, `TodayDonationSummary`, `DonateRequest/Result`.
- Alur: member mendonasikan WibuGem → gem masuk treasury clan + dikonversi
  menjadi **EXP clan** dan **EXP grade** member.
- Ada target donasi harian (`bottomsheet_clan_donation_target`), limit harian
  ("Sisa limit hari ini"), dan status "Sudah donasi / Belum donasi" per member.
- Dialog donasi: `dialog_clan_donate.xml`, `dialog_clan_donate_exp.xml`,
  `dialog_clan_level_progress.xml`.

### 6.3.4 Level clan

- Level clan membuka **kapasitas member, role, dan tampilan ribbon yang lebih
  kuat** (string `lint_naikkan_level_akun_wibuku_kamu_dan_d_6662f4d0`).
- Badge berubah mengikuti level clan (`clan_badge_tiers_subtitle`:
  "Ujung badge berubah saat level clan naik").
- Progres: `ClanProgressionRow`.

## 6.4 Gacha — dua jenis

### 6.4.1 Gacha Clan (di dalam clan)

- Fragment `ClanGachaFragment`, model `ClanGachaPool`, `ClanGachaPity`,
  `PityInfo`, `GachaPullRequest`, `GachaPullOutput`, `PullResult`,
  `ClanGachaPullRow`, `GachaHistoryResponse`.
- **Biaya:** pull memakai **treasury clan** ("Pull dari treasury…").
- **Pembatasan:** hanya Leader & Vice Leader yang bisa pull.
- **Pity system:** ada (`PityInfo`, `ClanGachaPity`) — mekanisme jaminan
  dapat item langka setelah sejumlah pull (angka pastinya dari server).
- **Duplikat:** item duplikat mendapat refund sebagian
  (`gacha_duplicate_refund_pct` di remote config; string
  "%1$d baru · %2$d duplikat").
- **Hadiah:** badge, banner, warna clan (`ClanBadge`, `ClanBanner`, `ClanColor`),
  item langka (`ClanRarity`); item yang didapat bisa langsung dipakai
  ("Pakai sekarang" → `EquipRequest`, "Badge clan sudah diperbarui").
- **Item terkunci** di editor identitas: "Item ini bisa didapat dari gacha clan"
  → tombol "Ke Gacha".
- **Riwayat:** `bottomsheet_clan_gacha_history` ("Riwayat pull", "Lihat semua
  riwayat ›").
- **Biaya & versi:** `gacha_cost`, `gacha_min_version_code` (gacha butuh
  versi APK minimum), `gacha_coming_soon` (bisa dimatikan server-side).
- **Angka default (deep research, dari synthetic ctor `MyAppConfig`):**
  `gacha_cost` = 10, `gacha_min_version_code` = 64,
  `gacha_duplicate_refund_pct` = 50 (refund duplikat 50%). Nilai ini default
  bawaan APK; server bisa mengubahnya lewat remote config.

### 6.4.2 Gacha umum (koleksi wallpaper)

- Fragment `GachaFragment`, `GachaCatalogFragment`; model `GachaCatalogItem`,
  `GachaItem`, `GachaHome`, `GachaPullResult`, `GachaPullSingle`, `GachaUserItem`.
- Hadiah: **wallpaper** yang bisa dipakai sebagai background komentar
  ("Koleksimu masih kosong. Nanti setiap wallpaper yang berhasil kamu summon
  akan masuk ke sini dan bisa dipakai sebagai background komentar").
- Katalog item + pull tunggal (`GachaPullSingle`) dan multi-pull
  ("Gacha %1$d× lagi").
- `enable_gacha` di remote config mengontrol keduanya.

## 6.5 Charisma — sistem "Love"

- Model: `CharismaStatus`, `CharismaTierConfig`, `CharismaFans`, `CharismaFan`,
  `CharismaSource`, `CharismaGiveResult`, `CharismaLoveMessageData`, `TopCharisma`.
- Aturan: **1 Love yang diterima = 1 Charisma.**
- Tier: makin tinggi tier, makin heboh tampilannya (`charisma_tiers_subtitle`).
- Batas harian memberi Love: berbeda untuk akun gratis vs premium
  (`charisma_daily_limit_free` / `charisma_daily_limit_premium`) — default:
  gratis 2/hari, premium 5/hari (deep research).
- Syarat memberi: level minimum (`charisma_give_min_level`) — default 25.
- Tampilan: `CharismaAuraView`, `CharismaChipView`, `CharismaMedalView`;
  halaman khusus `home_charisma_page`.
- Pesan Love: `CharismaLoveMessageData`.

## 6.6 Energi — menonton memakai energi

- `max_energy` (kapasitas), `energy_per_episode` (biaya per episode),
  `energy_recharge_amount` (jumlah isi ulang per periode).
- **Angka default (deep research):** `max_energy` = 2, `energy_per_episode` = 1,
  `energy_recharge_amount` = 2. Nilai ini default bawaan APK; server bisa
  mengubahnya lewat remote config.
- Ini adalah mekanik pembatas tontonan (energy-gated watching).
- Kemungkinan ada isi ulang via item/premium (tidak terkonfirmasi statis).

## 6.7 Mini game

### WibuFish (game mancing)

- Fragment `WibuFishFragment` + activity deep link `WibuFishLinkActivity`.
- Web: `https://fish.wibuku.app/` (path `/s/` dan `/i/` — kemungkinan
  share/invite), skema `wibuku://wibufish` dan `wibuku://minigame/wibufish`.
- Remote config: `enable_wibufish`, `wibufish_released`, `wibufish_coming_soon`.
- `MiniGameFragment` sebagai wadah mini game umum.
- (Catatan konteks: pengguna sebelumnya menyebut pengingat harian memancing di
  "Wibufish" — konsisten dengan fitur ini.)

### WibuZoo

- Fragment `WibuZooFragment`; remote config `enable_wibuzoo`,
  `wibuzoo_coming_soon`.
- Detail mekanisme tidak terlihat dari model (tidak ada model `wibuzoo.*`
  bernama jelas — kemungkinan logikanya di kelas obfuscate / web).

## 6.8 Leaderboard, donatur & giveaway

- `LeaderboardFragment`, `LeaderboardResponse/Row`; "Kamu masuk Top 10!".
- `TopGiver`, `TopGiverUser`, `TopDonorBadgeEntry/Payload`, `TopDonorTimeline` —
  donatur teratas tampil di home.
- Giveaway anime: buat giveaway (`CreateGiveawayResponse`), klaim
  (`ClaimGiveawayResponse`), batas klaim harian (`giveaway_claim_daily_limit`),
  pengali biaya (`giveaway_cost_multiplier`), gift harian
  (`exp_per_day_gift`, `gift_daily_limit`, `gift_cost_multiplier`).
- Gift premium ke teman: `GiftPremiumResponse`.

## 6.9 Keterkaitan dengan Premium

- Premium menaikkan batas: teman (`friend_limit_premium`), charisma harian,
  kemungkinan energi (tidak terkonfirmasi eksplisit).
- Harga mulai Rp 12.000, sekali bayar (lihat `05-Fitur.md` §5.10).

## 6.10 Yang belum terjawab (butuh runtime)

- Angka default kini terpetakan (deep research): `gacha_cost` 10,
  `max_energy` 2, `energy_per_episode` 1, refund duplikat 50% — tapi nilai
  aktual dari server bisa berbeda. Masih belum terjawab: pity threshold,
  harga item, drop rate gacha.
- Apakah WibuGem bisa dibeli dengan uang asli (top-up) atau hanya didapat
  dari aktivitas — tidak ada string top-up WibuGem yang ditemukan.
- Mekanisme detail WibuFish/WibuZoo (kemungkinan berbasis web di
  `fish.wibuku.app`).
- Drop rate gacha (tidak ada di APK — wajar, dari server).

## 6.11 Evidence ID REA

| Pemeriksaan | Evidence ID |
|---|---|
| `inspect-android-package` (parent) | `ev_2e2f96f83f3c6787ae1e3a7b0580de0117b6a33fc71a64ee5986669901a951d0` |
| `inspect-android-class` `MyAppConfig` (parent) | `ev_22d3905579dd11051cef8823ca1ab3825fb419508a91f9cb31b9c8b8ef658961` |
| `search-android-classes` `wibuku.app.wibuku` | 275 kelas (clan 61, gacha 6, charisma 8) |
