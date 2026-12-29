# Seiko 5 Sports Orange (SRPD59) — Projek Watchface Xiaomi Watch S5 41mm

## Isi Pakej
- `images/dial_466.png` — Dial oren sunburst *edge-to-edge* 466×466 (tanpa bezel luar, tanpa subdial kosong, tanpa jarum GMT)
- `images/hand_hour.png`, `hand_minute.png`, `hand_second.png` — 3 jarum klasik lutsinar (center pivot `233, 233`)
- `images/day_0.png`–`day_6.png` — Sprite hari (`SUN` merah, `MON`–`FRI` hitam, `SAT` biru)
- `images/date_0.png`–`date_9.png` — Sprite digit tarikh
- `images/preview.png` — Pratonton penuh 466×466 (10:09:35, SUN 29)
- `Seiko5_Orange.fprj` — Fail projek XML EasyFace
- `.github/workflows/build-watchface.yml` — Workflow GitHub Actions (`windows-latest` + `m0tral/EasyFace`)

## Cara Compile Guna Telefon (GitHub Actions)
1. Cipta repository baharu di GitHub (contoh: `seiko5-watchs5`).
2. Ekstrak ZIP ni dan muat naik semua fail termasuk folder `.github/workflows/build-watchface.yml` dan folder `images/`.
3. **Semak `DeviceType` untuk Mi Watch S5:** dalam `Seiko5_Orange.fprj`, `DeviceType` diletakkan sebagai placeholder `WATCH_S5_ID` kerana ID numerik spesifik Mi Watch S5 bergantung pada versi keluaran `m0tral/EasyFace` yang dimuat turun. Kau boleh masukkan ID sebenar melalui *input* `device_type` masa jalankan tab **Actions → Run workflow**.
4. Bila build selesai, *download* artefak **`Seiko5_Orange_WatchS5_Build`**, ekstrak fail **`.face` / `.bin`**.
5. Buka fail `.face` / `.bin` tu guna **Gadgetbridge** → tekan **Install**!
