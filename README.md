# SpecialtyCombat (Purpur 1.21.11)

Plugin combat berbasis **Java 21 + Paper API 1.21.11** dengan 5 Specialty Combat, 4 ability umum, GUI menu, OP Permission Book, integrasi LuckPerms & PlaceholderAPI, serta reload tanpa restart server.

## Cara Build Menjadi `.jar`

### Opsi A — Tanpa PC (Langsung dari HP Android via GitHub Actions, ±1 menit)
1. Upload seluruh isi folder project ini ke repository GitHub baru (mis. `SpecialtyCombat`).
2. Buka tab **Actions** → pilih workflow **Build SpecialtyCombat Plugin** → klik **Run workflow** (otomatis jalan juga saat push ke `main`).
3. Setelah hijau (centang), buka run tersebut → download artifact **SpecialtyCombat-JAR** → ekstrak dan masukkan `SpecialtyCombat-1.1.0.jar` ke folder `plugins/` server Purpur 1.21.11.

### Opsi B — Lokal di PC (Maven + JDK 21)
```bash
mvn clean package
```
File hasil build ada di `target/SpecialtyCombat-1.1.0.jar`.

## Dependensi Opsional (`softdepend`)
- **LuckPerms** (sangat disarankan): agar OP Book bisa langsung memberikan permission `specialtycombat.use.<id>` dan `combo.spesialis`.
- **PlaceholderAPI**: agar placeholder `%specialis_%` (dan variannya) aktif.

## Daftar Specialty & Permission
| Specialty | Permission | Ringkasan |
|---|---|---|
| Fisherman | `specialtycombat.use.fisherman` | Aktif otomatis saat kena damage (atau klik kanan 2x pancing). Peluang 10% mencabut item pegangan lawan, visual terbang ke kita & masuk inventory. |
| Pyroman | `specialtycombat.use.pyroman` | Fireball jeda `0.5s`, damage lebih tinggi, fire-ticks lebih lama, tahan api sendiri. |
| Aegis | `specialtycombat.use.aegis` | Snowball biasa berubah menjadi dinding `PACKED_ICE` **3 tinggi × 4 lebar** (15 detik, tidak bisa hancur). |
| Boxer | `specialtycombat.use.boxer` | Tangan kosong (`AIR` ketat). Knockback tinggi & damage scaling (mulai HP 70% ke bawah, makin deras < 30%) dengan cap config. |
| Kidnapper | `specialtycombat.use.kidnapper` | Simpan mob vanilla/netral/hostile/custom hostile ke spawn egg (`EntitySnapshot`). Hostile wajib HP < 20%, anti-NPC, cooldown, anti-spawner exploit. |
| Combo | `combo.spesialis` | Membuka Slot 2 sehingga bisa memakai 2 Specialty bersamaan. |

## Ability Umum (Semua Player)
- **Glowall Snowball**: Snow block **2 tinggi × 3 lebar**, durasi **5 detik**.
- **Fireball**: Klik kanan Fire Charge, meledak & terbakar, jeda **2 detik** (Pyroman **0.5 detik**).
- **Cambuk Pancing**: Visual tali pancing vanilla (klik kanan). Jika kail menyentuh air → mancing biasa. Jika tidak → hit damage **5** + dorong belakang, tarik → push lebih kuat ke depan.
- **Angkat Chest**: Jongkok + Klik Kiri angkat (`BlockDisplay` di atas kepala), Jongkok + Klik Kanan taruh. Cek izin buka & hancurkan via plugin proteksi lain, gagal & kembali ke lokasi asal jika darah < 30% atau disconnect/mati/crash. Mendukung data item modern (Data Components/NBT/MMOItems) via `ItemStack.serializeItemsAsBytes()`.

## PlaceholderAPI
- `%specialis_%` — nama Specialty aktif (alias utama)
- `%specialis_name%` — nama Specialty aktif
- `%specialis_slot1%` / `%specialis_slot2%`
- `%specialis_count%` / `%specialis_max%`
- `%specialis_fisherman_active%`
- `%specialis_chest_carrying%`

## Command
- `/speciality menu` (alias `/specialty`, `/specialis`, `/sp`) — buka GUI Specialty
- `/speciality info [player]` — cek status aktif
- `/speciality books` — GUI OP ambil buku permission
- `/speciality givebook <fisherman|pyroman|aegis|boxer|kidnapper|combo> [player] [amount]`
- `/speciality reload` — reload config, messages, dan re-validasi player
- `/speciality forceclear <player>` — reset Specialty player
- `/speciality restorechest <player>` — paksa kembalikan chest yang sedang diangkat player


## Changelog v1.1.0
- **Kidnapper**: Mendukung semua `LivingEntity` non-Player/non-ArmorStand (termasuk mob custom). Jika `createSnapshot()` gagal, otomatis fallback ke penyimpanan PDC (`EntityType`, nama, HP, baby, equipment). Jika mob tidak memiliki spawn egg bawaan, otomatis memakai `EGG` (telur ayam) dengan efek enchanted glint dan dicegah terlempar.
- **Angkat Chest**: Memperbaiki chest hilang/tidak terlihat di atas kepala (ganti `BlockDisplay` ke `ItemDisplay` `NONE` 1:1 scale), mengunci `pitch = 0.0f` agar selalu lurus tegak, dan memperbaiki isi chest hilang saat diletakkan dengan menulis ke live `BlockState` (`getState(false)`).
- **Cambuk Pancing**: Arah default berubah ke `TOWARD_PLAYER` (tarik kuat ke pemancing), menambahkan damage tarik 50% dari damage awal, dan scaling damage berdasarkan enchantment pada pancingan.
- **Glowall**: Menambah suara jelas saat terbentuk, cooldown lempar `0.8` detik dengan indikator visual di hotbar, dan mendorong keluar player/entity yang berada di area dinding agar tidak stuck.
- **Fireball / Pyroman**: Memperbaiki `specialtycombat.bypass.cooldown` menjadi `default: false`, menambah indikator cooldown hotbar, dan memperjelas perbedaan Pyroman (`0.5` detik) vs Normal (`2.0` detik).
- **Fitur Baru - Lempar TNT**: Memegang TNT + punya Flint & Steel di hotbar -> klik kanan untuk menyalakan di atas kepala (mengurangi durability Flint & Steel, ada hitung mundur actionbar), klik kanan lagi untuk melempar dengan sisa waktu fuse yang akurat, atau meledak di diri sendiri jika waktu habis.
