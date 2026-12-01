# 06 — Game & Gacha: ADA — Mekanisme Lengkap — Donghive 6.0

> **Jawaban singkat: YA, ADA — dan ini salah satu sistem terbesar di aplikasi.**
> Quest harian/mingguan, gacha hadiah quest, peti mingguan (loot-box),
> achievement + badge, level + EXP + booster, koin, leaderboard, clan, dan
> giveaway — semuanya berbasis server (model + endpoint Retrofit + string UI
> Compose). Berbeda dari Wibuku (Clan 61 model + gacha clan + Charisma +
> energi + WibuFish/WibuZoo), Donghive **tidak punya** mini-game, energi,
> gem, atau charisma.
> Semua bukti di bawah berasal dari string pool DEX, nama model, endpoint
> API, dan string resource APK — bukan dari menjalankan aplikasi.

## 6.1 Bukti pencarian yang dilakukan

Pencarian yang membuktikan keberadaan (bukan ketiadaan):

1. String pool DEX (79.870 string): label `GACHA`, `QUEST HARI INI`,
   `QUEST MINGGUAN`, `Peti Mingguan`, `ACHIEVEMENT BARU!`, `Leaderboard`,
   `Booster EXP`, `KOIN`, `Clan ini private`.
2. Model bernama eksplisit: `DailyQuestGachaResult`, `DailyQuestPrize`,
   `DailyQuestReward`, `AchievementClaimReward`, `ExpBoost`, `CoinLedgerEntry`,
   `LeaderboardEntry`, `Clan`, `GiveawayItem`.
3. Endpoint Retrofit: `api/v1/quest/*` (daily, weekly-chest, achievements,
   boosts, coins), `api/v1/clans/*`, `api/v1/giveaway/*`,
   `api/v1/type-leaderboard/*`.
4. Route: `DailyQuestRoute`, `LeaderboardRoute`, `GiveawayMineRoute`;
   halaman `page.clan`, `page.lb`, `page.lb_home`, `page.giveaway_winners`,
   `page.giveaway_won`.
5. Komponen `presentation/components/badge/AchievementBadgeKt` (render ikon
   badge di Compose).
6. Pencarian negatif yang sistematis (lihat §6.9) untuk membuktikan apa yang
   TIDAK ada.

Catatan hitungan mentah bisa menipu: `quest` 883 hit sebagian besar
substring `request` (mis. `QuestionAnswer`, `BringIntoViewRequester`);
`exp` 882 hit sebagian besar `Expected`/`exponential`; `mission` 108 hit
sebagian besar `permission`/`transmission`; `point` 145 hit sebagian besar
`Point` grafis; `draw` 298 hit sebagian besar `onDraw`/`withdraw`. Semua
klaim ADA di bawah didasarkan pada string/model/API bernama eksplisit
`com.anichin.donghub…quest/clan/leaderboard/achievement`, bukan hitungan
mentah.

## 6.2 Mata uang & sumber daya

| Nama | Bukti | Fungsi |
|---|---|---|
| **Koin** | `KOIN`, `koin`, `Belum ada riwayat koin`, `CoinHistoryData`, `CoinLedgerEntry`, `CoinHistoryResponse`, `api/v1/quest/coins`, `AchievementClaimReward(coins=…)` | Mata uang gamifikasi: didapat dari achievement (dan kemungkinan quest/peti); dipakai untuk beli booster — ada riwayat/ledger |
| **EXP** | `profile_component_level_max_getxp = Cara dapatkan XP →`, `Dialog EXP Reward`, `ProfileDataResponse.Leveling`, `LoginResponse.LevelingInfo`, `HistoryLeveling` | Poin level: dari menonton episode, komentar, bonus, quest, peti. Ada level maksimum (`🎉 Level Maksimum Tercapai!`) |
| **Booster EXP** | `Booster EXP`, `Booster EXP Nonton`, `BELI BOOSTER`, `Booster berhasil dibeli`, `Booster diaktifkan`, `api/v1/quest/boosts`, `boosts/buy`, `boosts/{id}/activate`; model `ExpBoost`, `ExpBoostInfo`, `ExpBoostShopItem` | Pengali EXP nonton selama durasi booster; menumpuk dengan premium; didapat dari peti mingguan atau dibeli |
| **Dekorasi profil** | `DailyQuestRewardDecoration(memberDecorationId=…)`, `AchievementBorder(memberDecorationId=…)`, `ProfileFrame`, `ProfileEffect` | Hadiah gacha/achievement berupa frame, efek, background, badge, avatar profil |
| **Hari premium / voucher** | `GiveawayEligibility(premiumDaysLeft=…)`, `GiveawayVoucherGroup`, `api/v1/premium/vouchers` | "Mata uang" giveaway: hari premium & voucher yang bisa dibagi-bagi |

Tidak ada gem, energi, atau mata uang premium lain (lihat §6.9).

## 6.3 Gacha — ADA (sebagai hadiah quest & peti)

- String label: `GACHA`, `Hadiah gacha, coba keberuntunganmu`.
- Model: `DailyQuestGachaResult(questTitle=…)`,
  `DailyQuestPrize(tier=…)`, `chestResultOf(…DailyQuestStatus;)
  …DailyQuestGachaResult`, field string `, gacha=` dan `, gachaResult=`,
  `dismissGachaResult`.
- Mekanisme yang terbaca: menyelesaikan daily quest → klaim → hasil acak
  (gacha) berupa hadiah tiered (`DailyQuestReward(exp=…, decoration…)` —
  `DailyQuestRewardDecoration(memberDecorationId=…)`), termasuk dekorasi
  profil. Ini gacha hadiah, bukan gacha karakter/SSR.
- **Peti mingguan (weekly chest) — bentuk gacha kedua:** string
  `Peti Mingguan`, `Buka Peti`, `Buka peti mingguan`, `BUKA PETI...`,
  `Ketuk peti 3x untuk membuka`, `Peti dibuka`, `Peti terbuka`,
  `Peluang Peti Mingguan` / `Peluang peti mingguan` (ada layar
  peluang/drop-rate!), `PETI MINGGUAN`; API `api/v1/quest/weekly-chest/open`;
  konteks: `Belum ada booster. Dapatkan dari peti mingguan atau beli di
  bawah.` Jadi peti mingguan adalah loot-box berkala berisi booster/koin/EXP.
- Tidak ada kata "gacha" di `strings.xml` — semua bukti gacha berasal dari
  string pool DEX (UI Compose).

## 6.4 Quest (harian & mingguan) — ADA

- String: `QUEST HARI INI`, `QUEST MINGGUAN`, `Quest harian`,
  `Quest mingguan`, `Quest selesai`, `quest siap diklaim`,
  `Gagal klaim quest`, `Gagal memuat quest harian`.
- Model/API: `DailyQuest(id=…, tab=…)`, `DailyQuestStatus(date=…)`,
  `DailyQuestUiState`, `DailyQuestRoute(initialTab=…)`,
  `QuestGuide(title=…)`, `QuestGuideSection(id=…)`; endpoint
  `api/v1/quest/daily`, `api/v1/quest/daily/check-in`,
  `check-in-status`, `daily/quests/{id}/claim`, `api/v1/quest/`.
- Check-in harian: `Cek-in hari ini siap diklaim`,
  `CheckInReward(exp=…)`; hadiah quest = EXP + dekorasi (`DailyQuestReward`).
- Profil menampilkan quest: `MainProfileDailyQuestData(title=…)`.

## 6.5 Achievement + Badge — ADA

- `presentation/components/badge/AchievementBadgeKt$…smali` (65 baris):
  hanya lambda gambar Compose — komponen render ikon badge, bukan logika
  klaim. Logika ada di server + layar quest.
- String: `ACHIEVEMENT BARU!`, `Achievement`, `Achievement diklaim`,
  `Achievement disimpan`, `Achievement yang kamu peroleh bisa dipilih untuk
  ditampilkan di profil.`, `Atur Achievement`, `Belum ada achievement`,
  `Ada achievement yang bisa diklaim`, `Achievement disembunyikan
  pemiliknya`, `Achievement gagal diklaim`.
- Model/API: `AchievementBadge(id=…)`,
  `AchievementItemBadge(imageUrl=…)`,
  `AchievementBorder(memberDecorationId=…)`, `AchievementGroup`,
  `AchievementItem`, `AchievementsData(groups=…)`,
  `AchievementClaimReward(coins=…)`, `AchievementClaimTotals(coins=…)`,
  `AchievementClaimAllData`; endpoint `api/v1/quest/achievements`,
  `achievements/items`, `achievements/{id}/claim`, `achievements/claim-all`,
  `achievements/showcase`, `achievements/members/{memberId}/badges`.
- Badge tampil di profil: `MainProfileBadgeStripData`, `BadgeShowcaseRoute`,
  `profile/badges` API; badge juga ada di chat (`senderBadgeSize`,
  `predefinedBadges`, `selectedPredefinedBadgeId/Url`, `showBadgePicker` —
  badge chat yang bisa dipilih).
- Hadiah achievement = **koin** (`AchievementClaimReward(coins=…)`).

## 6.6 Level + EXP + Booster — ADA

- String: `profile_component_level_max_getxp = Cara dapatkan XP →`,
  `profile_component_level_max_subtext = 🎉 Level Maksimum Tercapai!`,
  `profile_user_level = %1$s`; `Dialog EXP Reward`;
  `exp_reward_dialog_default/enabled` (Remote Config).
- Model: `ProfileDataResponse.Leveling`, `profile.Leveling`,
  `LoginResponse.LevelingInfo`, `HistoryLeveling`,
  `MainProfileLevelData(title=…)`, `userLevel`, `profileLevels`.
- Sumber EXP: `Kalikan EXP dari menonton episode selama durasi booster.
  Ditumpuk dengan premium. EXP komentar, bonus, quest, dan peti tidak ikut
  dikali.` → EXP dari: menonton episode, komentar, bonus, quest, peti. Ada
  level maksimum (ada teks "Level Maksimum Tercapai").
- **Booster EXP — ADA:** `Booster EXP`, `Booster EXP Nonton`,
  `BELI BOOSTER`, `Beli booster`, `Booster berhasil dibeli`,
  `Booster diaktifkan`, `Booster x…`, `Belum ada booster aktif`,
  `Gagal membeli booster`, `Gagal memakai booster`; API
  `api/v1/quest/boosts`, `boosts/buy`, `boosts/{id}/activate`; model
  `ExpBoost`, `ExpBoostInfo`, `ExpBoostShopItem`, `ExpBoostsData`.

## 6.7 Leaderboard — ADA

- String: `Leaderboard`, `Buka leaderboard`,
  `Failed to load home leaderboard`, `Failed to load leaderboard`,
  `Failed to load leaderboard options`.
- Model/API: `LeaderboardEntry(rank=…)`, `LeaderboardHomeBoards`,
  `LeaderboardHomeResponse`, `LeaderboardHomeTypeSection`,
  `LeaderboardMeData`, `LeaderboardOptions`, `LeaderboardPodium`,
  `LeaderboardBoardOption`, `LeaderboardPeriodOption`,
  `LeaderboardTypeOption`; endpoint `api/v1/type-leaderboard/home|me|
  options|podium|rank`; halaman `page.lb`, `page.lb_home`; route
  `LeaderboardRoute`. Ada podium + peringkat personal ("me") + opsi
  periode/tipe.

## 6.8 Clan — ADA (terbatas, berbasis server)

- String: `Clan ini private`, `Daftar anggota hanya bisa dilihat oleh
  anggota clan.`, `Gagal memuat anggota clan`, `Gagal memuat clan`,
  `Lihat clan `; model `Clan(id=…)`, `ClanMembersData(memberCount=…)`,
  `ClanMembersResponse`; API `api/v1/clans/items`,
  `api/v1/clans/{id}/members`; halaman `page.clan`; referensi
  `clans_catalog.json` (dipakai dari smali obfuscate `ce1.smali`); state UI
  `UiState(clan=…)`.
- Catatan: tidak ditemukan endpoint create/join/leave clan di string pool —
  hanya `items` (katalog) dan `{id}/members`. Kemungkinan clan bersifat
  katalog/lihat-anggota (atau pembuatan via SDUI/server), belum terkonfirmasi
  dari statis. Jauh lebih kecil dibanding sistem Clan Wibuku (61 model +
  donasi + gacha clan + treasury + role).

## 6.9 Giveaway — ADA (terkait premium & voucher)

- API lengkap: `api/v1/giveaway/` (create, cancel, claim, mine, options,
  state, winners, won); model `GiveawayItem`, `GiveawayWinner`,
  `GiveawayEligibility(premiumDaysLeft=…)`, `GiveawayBuyPlan`,
  `GiveawayPaymentMethod`, `GiveawayVoucherGroup`, `GiveawayQuota`,
  `GiveawayClaimData`; string `Buat Giveaway`, `Batalkan giveaway?`,
  `Belum ada giveaway`, `Pemenang giveaway`, `Gagal klaim giveaway`,
  `Gagal membuat giveaway`, `GIVEAWAY_PREMIUM_TOO_SHORT`,
  `GIVEAWAY_NOT_ENOUGH_VOUCHERS`, `GIVEAWAY_QUOTA_EXHAUSTED`,
  `… hari premium ditahan untuk giveaway aktif. Slot yang belum diklaim akan
  dikembalikan saat giveaway selesai.`; route `GiveawayMineRoute`; halaman
  `page.giveaway_winners`, `page.giveaway_won`. Giveaway = bagi-bagi hari
  premium/voucher antar pengguna, dengan kuota & syarat premium.

## 6.10 Hasil negatif (dicari, tidak ditemukan)

| Sistem | Pencarian | Hasil |
|---|---|---|
| Mini-game / fish / zoo / pet | `fish` (3 hit: hanya `goldfish`/`sailfish` — nama font/ikon, bukan fitur), `zoo` (14 hit: semua `zoom`/`DigitalZoomRatio` dsb.), `pet` (hit relevan hanya `peti` = chest, lihat §6.3), `mini game`/`minigame` (0), `charisma` (0) | **TIDAK ADA** |
| Energi / stamina | `energy` 1 hit: `FlashEnergy` (kelas library kamera) | **TIDAK ADA** |
| Gem (mata uang premium) | `gem` 60 hit: semua `arrangement`/`PackageManager`/`engagement` (substring), 0 "gem" sebagai mata uang | **TIDAK ADA** |
| Top-up / donasi | `topup` 0, `donate` 0 | **TIDAK ADA** |
| Lucky draw / spin | `lucky` 0; `spin` 19 hit: semua `Spinner` (Android widget) / `isPinned` / encoder "spinning" | **TIDAK ADA** sebagai fitur; unsur acaknya sudah tercakup gacha/peti (§6.3) |
| VIP | `vip` 5 hit, tidak ada string UI VIP (hanya noise) | **TIDAK ADA** label VIP; tier berbayarnya bernama **Premium** |
| Gacha karakter / koleksi karakter | tidak ada model `Character`/summon; gacha hanya hadiah quest/peti | **TIDAK ADA** |

## 6.11 Yang belum terjawab

- Isi hadiah gacha/peti & peluang pastinya — ada layar `Peluang Peti
  Mingguan` tapi angkanya dari server.
- Cara membuat/gabung clan (hanya endpoint katalog + anggota yang terlihat).
- Apakah koin bisa dibeli dengan uang asli (tidak ada endpoint top-up;
  pembelian yang terlihat hanya premium & style-shop via gateway).
- Harga booster & nilai tukar koin — dari server.
