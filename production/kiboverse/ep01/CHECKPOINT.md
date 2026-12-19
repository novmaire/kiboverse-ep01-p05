# CHECKPOINT — Kiboverse Episode 01: "Kota yang Bisa Dilipat"

- **Episode ID**: `ep_kiboverse_001_kota_dilipat`
- **Draft ID**: `draft_ep_kiboverse_001_kota_dilipat`
- **Tahap selesai**: **Paket 01–05 / 07 — Adegan 01–08, Shot 01–17 (`00:00–01:13`)**
- **Status tahap**:
  - **Paket 01**: Tersimpan & dipertahankan utuh (`cast: 12`, profil terkunci Kibo & Lumi tidak diubah, `missing_asset` `unresolvedCount: 11`, 12 segmen VO `waiting_vo`).
  - **Paket 02**: Lokasi `loc_valley` + 14 definisi kustom + 30 instance inti (01–30) tersimpan & dipertahankan utuh.
  - **Paket 03**: 59 instance properti (01–59), rig artikulasi lipat/buka reusable & data-driven, tekstur papan `p_warning`, penyambungan jalan `p_road_old` → `p_road_link`, pencegahan Z-fighting koplanar tersimpan & dipertahankan utuh.
  - **Paket 04**: 4 adegan (`scene_01..04`), 9 shot (`shot_01..09`), durasi `00:00–00:35`, 18 motion cues, 19 expression cues, 28 prop cues — **dipertahankan utuh & lulus uji regresi penuh**.
  - **Paket 05**: **4 adegan baru (`scene_05..08`), 8 shot baru (`shot_10..17`), timeline `00:35–01:13` (`38s`)**, total episode menjadi **`8` adegan, `17` shot, `35` motion cues, `35` expression cues, `44` prop cues**.
- **Format target**: `9:16` · `1080×1920` · `30 FPS` · `R15` · unit dunia `cm` · target durasi episode `105 detik` (diimplementasikan penuh s/d `73 detik`)
- **Tahap berikutnya**: **Paket 06** (**BELUM DIMULAI**).

---

## 1. Ringkasan yang Dikerjakan pada Paket 05

1. **Seluruh hasil Paket 01–04 dipertahankan utuh**: `cast` 12 karakter (profil permanen Kibo & Lumi tidak disentuh), 10 NPC, `scriptText`, 12 segmen narasi `cue_narr_01..12` (menautkan `cue_narr_05..08` ke `scene_05..08` tanpa mengubah teks/timing/`waiting_vo`), `15` definisi properti, `59` instance properti, `visualSpec` (`siang_outdoor`), `unresolvedCount: 11`, seluruh `scene_01..04`, `shot_01..09`, Paket 04 `propCues` (`0–35s`), dan episode lama `ep_mxsqjqeh_4gwfa` tidak disentuh.
2. **Adegan 05–08, Shot 10–17 (`stage-05.json` → `stage-05-merged.json`)**:
   - **Adegan 05 (`00:35–00:43`) — Kibo dan Lumi Mengumpulkan Bangunan**:
     - **Shot 10 — Muat kotak ke truk (`35–39s`, WIDE, `static`, `32 mm`)**: Pintu cargo belakang `p_truck` terbuka (`openRatio: 1`, `105°`). Kibo `carry` `p_box_1` (`netral`), Lumi `reach` `p_box_2` (`senang`), Tegar `point` mengarahkan ke cargo (`netral`). `p_box_1/2/3` ditempatkan ke slot lokal terpisah tanpa overlap di cargo `p_truck`: `p_box_1 (-55,74,-210)`, `p_box_2 (0,74,-210)`, `p_box_3 (55,74,-210)`.
     - **Shot 11 — Tugas tampak mudah (`39–43s`, MEDIUM LONG, `static`, `35 mm`)**: Kibo `nod` + `senang`, Lumi `point` ke `p_hotel` + `senang`. Kamera dipindahkan dari spek PDF (`-8589,170,-1736`) ke sisi `+Z` bebas halangan (`-8395,185,320 -> -8395,110,-720`) agar tidak tertutup badan `p_truck` (`-8200,0,-1050`) sekaligus menampilkan kedua wajah aktor dan `p_truck` di latar belakang.
   - **Adegan 06 (`00:43–00:53`) — Aturan Dilanggar**:
     - **Shot 12 — Lumi menekan saklar (`43–47.5s`, FULL BODY, `static`, `35 mm`)**: Lumi berjalan ke `(-7200,0,755)` (`47 cm` horizontal dari tombol), menekan `p_switch.button` (`-7200,105,802`) via IK tangan kanan pada `45.2s` (**residual `0.69 cm`, `reachFailed: false`**, `pressedRatio: 0→1` mulai `45.2s`–`45.4s`). Kibo `look_turn` + `curiga`. Kamera memakai koordinat PDF penuh (`-7780,185,0 -> -7180,120,820`) dengan `subjectRef: { kind: 'actor', id: 'cast_lumi' }`.
     - **Shot 13 — Hotel melipat di depan mereka (`47.5–53s`, WIDE, `static`, `27 mm`)**: `p_hotel` melipat memakai rig Paket 03 (`fold 0→1`, `47.5–51.1s`) sambil tetap menyimpan metadata occupancy (`occupied: true, occupants: "cast_dara,cast_rafi,cast_vina,cast_nino", occupancyCount: 4, foldedDespiteOccupancy: true`, nol scale-down manusia), lalu hide pada `51.1s` dan swap ke `p_box_4` (`45×45×45`) di `(-6800,0,1450)`. Kibo `surprised` + `terkejut` (`92%`), Lumi `surprised` + `panik` (`95%`), keduanya mundur aman di luar collider.
   - **Adegan 07 (`00:53–01:03`) — Suara Dari Kotak**:
     - **Shot 14 — Kibo mendengar kotak (`53–58s`, MEDIUM LONG, `static`, `37 mm`)**: Kibo `crouch` + `curiga` (`84%`), Lumi `crouch` + `bingung` (`85%`). Metadata `p_box_4` mempertahankan `soundSource: "hotel_guests_and_receptionist_muffled"` & `noLipSyncOnCarriers: true`.
     - **Shot 15 — Hotel tetap melayani tamu (`58–63s`, MEDIUM LONG, `static`, `38 mm`)**: Lumi `point` + `bingung` (`88%`), Kibo `reach → carry` + `bingung` (`86%`). Pada `62.5s`, `p_box_4` di-attach ke kedua tangan Kibo tanpa menghilang dan tanpa lip-sync pada Kibo/Lumi.
   - **Adegan 08 (`01:03–01:13`) — Menuju Lahan Baru**:
     - **Shot 16 — Hotel terakhir masuk truk (`63–67s`, WIDE, `static`, `33 mm`)**: Kibo memindahkan `p_box_4` ke slot lokal cargo `p_truck` `(0,74,-135)` pada `64.4s` (tanpa overlap dengan `p_box_1..3`), Lumi `point` memastikan stabil, Tegar `reach` menutup pintu cargo (`openRatio 1→0`, `65.8–66.5s`).
     - **Shot 17 — Perjalanan ke lokasi baru (`67–73s`, ESTABLISHING, `pan`, `28 mm`, `farCm: 45000`)**: `0` pemeran luar (framing luas jalan penghubung & lembah). `p_truck` melaju mulus pada segmen tengah `(800,0,0) → (3400,0,0)` (`~4.37 m/s`), keempat kotak cargo (`p_box_1..4`) ikut transform parent `p_truck` secara presisi tanpa bergeser atau hilang, dan cut akhir `t=73.0s` tiba di `(7800,0,-800)`.
3. **Peningkatan reusable pada engine (tanpa hardcode episode)**:
   - `src/types/productionLayout.ts`: menambahkan field opsional `parentInstanceId?: string | null` pada `WorldPropState` dan `WorldPropCue` untuk dynamic prop-to-prop runtime attachment.
   - `src/studio/worldEngine.ts`: sanitasi & dependency sorting untuk `parentInstanceId` dinamis, dukungan reparent `attach`/`detach`, perbaikan shallow-merge `state.custom` pada `set_state`, serta lookup parent dinamis (`state.parentInstanceId ?? inst.parentId`).
   - `src/studio/worldBuilder.ts`: dukungan penekanan tombol horizontal sumbu `Z` (`p_switch.button`), putaran roda kendaraan berbasis jarak tempuh (`forwardDistCm / radiusCm`), dan pivot engsel ganda pintu cargo belakang (`105°` membuka ke luar arah `-Z`).

---

## 2. Perubahan File

### Kode Engine (Reusable, Non-Hardcoded)
- `src/types/productionLayout.ts`
- `src/studio/worldEngine.ts`
- `src/studio/worldBuilder.ts`

### Artefak & Data Episode
- `/production/kiboverse/ep01/stage-05.json` — fragment operasi Paket 05.
- `/production/kiboverse/ep01/stage-05-merged.json` — snapshot gabungan Paket 01–05 (`00:00–01:13`).
- `/production/kiboverse/ep01/paket-05-validation.json` — hasil validasi deterministik penuh `2,191` frame (`00:00–01:13` @ 30 FPS).
- `/production/kiboverse/ep01/missing-assets-report.json` — diperbarui (11 `missing_asset` Paket 01, 12 `waiting_vo`, 19 planned missing SFX: 5 Paket 04 + 14 Paket 05, plus hasil validasi Paket 05).
- `/production/kiboverse/ep01/CHECKPOINT.md` — file ini.
- `/public/assets/episodes/ep_kiboverse_001_kota_dilipat/episode.json` & `manifest.json` — tersimpan & terverifikasi via `POST /api/episodes/save` (`scenes: 8`, `shots: 17`, `motionCues: 35`, `expressionCues: 35`, `propCues: 44`, `unresolvedCount: 11`).

### File Utama yang Dijaga Utuh
- `src/studio/permanentCharacters.json`, `src/studio/permanentLibrary.json`
- `public/assets/characters/builtin-lumi-standar-utama/`
- `public/assets/episodes/ep_mxsqjqeh_4gwfa/`

---

## 3. Hasil Pengujian Aktual (`00:00–01:13`, `2,191` frame @ 30 FPS)

| Uji | Hasil | Detail |
| --- | --- | --- |
| `validateEpisodeWorld()` | **PASS** | `ok: true`, `propInstanceCount: 59`, `propCueCount: 44`, `errorCount: 0`, `warningCount: 0` |
| `validateEpisodeCameras()` | **PASS** | `ok: true`, `readyCount: 17/17`, `blockedCount: 0`, `errorCount: 0`, `warningCount: 2` (`line_of_action_180` non-blocking pada Shot 11 & Shot 12 karena pergeseran kamera Shot 11 menghindari `p_truck`) |
| `validateEpisodeProduction()` | **EXPECTED** | `0` invalid motion/expression, `0` warnings, `11` error `missing_asset` bawaan Paket 01 (tetap jujur) |
| Sweep deterministik `0..73s` (`2,191` frame @ 30 FPS) | **PASS** | `maxGroundErrCm: 0`, `humanScaleChanges: 0`, `reachFailureCount: 0`, `blockedEventSummary: []`, `outOfFrameCount: 0` |
| Sambungan Paket 04 → Paket 05 (`t=34.95–35.05s`) | **PASS** | Seluruh Paket 04 tetap utuh (`p_home` `[0,1]`, `p_school` `[0,1]`, `shot_06` `0` aktor, Bram `["berpikir","berbicara"]`), transisi ke Shot 10 bersih |
| IK tombol `p_switch.button` (Shot 12, `t=45.2s`) | **PASS** | `solved: true`, `reachFailed: false`, `residualCm: 0.69`, `pressedRatio: 0` (`45.2s`) → `1` (`45.4s`), `active: true` |
| Lipat `p_hotel` & occupancy (Shot 13) | **PASS** | Sebelum P05 `[0,0]`, Shot 13 `[0,1]`, swap bersih ke `p_box_4` di `(-6800,0,1450)` dengan `occupancyCount: 4`, nol scale-down manusia |
| Ekspresi Kibo & Lumi (Shot 12–15) | **PASS** | Kibo: `curiga`, `terkejut`, `curiga`, `bingung`; Lumi: `netral`, `panik`, `bingung`, `bingung` |
| Kontinuitas `p_box_1..4` & cargo truk (Shot 10, 15–17) | **PASS** | Nol overlap di `t=66.6s` & `t=70.0s`; `p_box_4` berpindah tanah → Kibo (`62.5s`) → cargo truk (`64.4s`) tanpa menghilang; pintu menutup `65.8–66.5s` |
| Perjalanan truk & parent muatan (Shot 17) | **PASS** | `0` aktor luar; truk `(800,0,0) → (2984.87,0,0)` (`t=67..72s`, `~4.37 m/s`), cut akhir `t=73s` di `(7800,0,-800)`; seluruh kotak mengikuti parent truk |
| Deterministic seek mundur & replay | **PASS** | Identik di 9 titik uji acak lintas `0.0–73.0s` (`seekDiffs: []`) |
| Pratinjau visual WebGL 3D headless (`9:16`) | **TERBATAS** | Container tidak memiliki binary Chromium/Chrome/Playwright (`NO_SYSTEM_BROWSER`), sehingga tangkapan layar WebGL langsung tidak dapat dijalankan di sini; verifikasi visual penuh tetap perlu dibuka di browser pada tab **Pemutar 9:16**. |
| Sinkronisasi GitHub langsung dari shell | **TERBATAS** | Workspace container bukan repositori git lokal (`.git` tidak ada), sehingga `git push` tidak dapat dilakukan dari terminal; gunakan tombol/dialog **GitHub** di AI Studio untuk menyimpan progres ke repositori yang sama. |

---

## 4. Issue Belum Selesai, Aset Kurang & Catatan Jujur

1. **Dipertahankan dari Paket 01 (`missing_asset`, `unresolvedCount: 11`)**:
   - **Kibo (`char-1797480322252-b4imh`)**: 7 file bundle karakter belum ada di disk (`/assets/hair/Rambut_Perak.glb` tetap tersedia).
   - **10 NPC**: rambut GLB, outfit kustom, dan aksesori sesuai PDF Paket 01 belum tersedia di library aktif.
   - **12 segmen narasi VO**: masih `waiting_vo`.
2. **SFX rencana belum tersedia (total `19` file, `missing_asset`)**:
   - Paket 04 (5): `0.25s klik engsel`, `1.00s mekanisme lipat`, `3.35s pop kompresi`, `5.50s langkah trotoar`, `12.90s klik mekanis ringan`.
   - Paket 05 (14): `35.70s angkat box`, `37.90s box menapak cargo`, `45.20s klik tombol`, `46.10s alarm pendek`, `47.65s gear berat`, `51.10s pop hotel mini`, `54.00s suara tamu muffled`, `55.30s bel resepsionis`, `58.80s bel pesanan muffled`, `60.10s gumam tamu`, `64.40s box diletakkan`, `66.20s pintu truk klik`, `67.10s mesin truk lembut`, `71.50s rem ringan`.
3. **Deviasi teknis terdokumentasi**:
   - **Shot 01, 07, 08**: deviasi Paket 04 tetap dipertahankan (pergeseran kamera Shot 01, berhenti di kanopi `z=995` pada Shot 07, pemetaan `"serius" → berpikir/berbicara` pada Shot 08).
   - **Shot 11**: kamera digeser dari spek PDF (`-8589,170,-1736`) ke sisi `+Z` bebas halangan (`-8395,185,320 -> -8395,110,-720`) agar tidak terhalang `p_truck`; menghasilkan 2 peringatan non-blocking `line_of_action_180` pada Shot 11–12.
   - **Shot 12**: kamera tetap pada koordinat PDF (`-7780,185,0 -> -7180,120,820`) dengan `subjectRef: cast_lumi` agar Lumi tidak memicu deteksi halangan pada dirinya sendiri saat berjalan menuju tombol.
   - **Shot 10**: `p_box_1` & `p_box_2` diangkat langsung oleh Kibo & Lumi; `p_box_3` berpindah via cut off-screen ke slot cargo `(55,74,-210)` pada `38.6s` karena hanya Kibo & Lumi yang mengangkat kotak di frame.
   - **Koreksi kecil `maxPrematureCompact`**: pembacaan `0.0825` pada `t=49.77s` berasal dari `p_hotel` pada `foldRatio: 0.797`, yang sudah melampaui ambang `compressStartRatio` (`0.78`) pada rig Paket 03 — bukan kompresi prematur.
4. **Keterbatasan lingkungan**: tidak ada browser headless WebGL (`NO_SYSTEM_BROWSER`) dan tidak ada `.git` lokal untuk push otomatis.

- **Status Paket 06**: **BELUM DIMULAI** (menunggu verifikasi visual browser, sinkronisasi GitHub via AI Studio, dan instruksi lanjut).
