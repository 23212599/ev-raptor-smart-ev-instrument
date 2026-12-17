# EV RAPTOR MAKASSAR — Smart EV Instrument

**Versi source:** 0.5.0-gps-preview  
**Package:** `id.smartev.instrument`  
**Platform:** Android native, Kotlin, Jetpack Compose, landscape.

## Isi paket v0.5 preview
- Kerangka dashboard landscape dengan logo EV RAPTOR.
- Dua slot BLE GATT independen (BMS dan controller), masih transport-only.
- Bluetooth Classic RFCOMM/SPP untuk adaptor VOTOL BT04-E, dengan daftar perangkat paired dan HEX mentah.
- GPS speed dan trip dasar dengan informasi akurasi horizontal serta speed accuracy. Fix dengan akurasi buruk tidak dihitung ke trip.
- Konfigurasi manual tegangan nominal, kapasitas Ah dan konsumsi Wh/km.
- Status telemetri yang belum tersedia tetap `--`, tidak diisi angka contoh.

## Status integrasi perangkat
| Perangkat | Status |
|---|---|
| JK BMS | Belum ada decoder protokol Android; BLE transport saja |
| ANT BMS | Belum ada decoder protokol Android; BLE transport saja |
| FarDriver | Belum ada decoder; perlu identifikasi varian dan transport |
| VOTOL BT04-E | RFCOMM/SPP transport dan byte HEX mentah; decoder belum ada |
| GPS | Speed + akurasi + trip GNSS dasar; belum odometer persisten |

## Batasan penting
Ini **preview pengembangan**, bukan APK final dan bukan instrumen keselamatan tersertifikasi. Jangan gunakan sebagai satu-satunya speedometer kendaraan. GPS dipengaruhi gedung, cuaca, antena, kualitas chipset, dan kondisi langit; lakukan kalibrasi terhadap alat referensi. Tampilan transport connected tidak berarti telemetry valid.

Range yang ditampilkan dashboard saat ini adalah estimasi teoritis energi kapasitas penuh berdasarkan input manual `V × Ah ÷ Wh/km`. Ini **belum** range sisa baterai dan belum memakai SOC BMS. Range sisa baru boleh ditampilkan setelah parser BMS tervalidasi menyediakan remaining Ah/Wh atau SOC dan tegangan yang valid.

## Build
Buka folder `SmartEVInstrument` melalui Android Studio dengan JDK 17 dan Android SDK platform 35. Jalankan Gradle Sync, lalu `assembleDebug`. Paket ini belum menyertakan Gradle Wrapper; Android Studio dapat mengimpor project Gradle menggunakan distribusi Gradle yang dipasang/dikelola IDE.

## Data perangkat dari screenshot
- JK BMS: screenshot menampilkan kapasitas 110 Ah, sisa 79.8 Ah, SOC 73%, pack 83.70 V, arus 0.00 A, suhu sekitar 31°C dan sel terlihat sekitar 3.984–3.986 V. Nilai ini hanya catatan screenshot, bukan data live aplikasi.
- ANT BMS: screenshot awal memperlihatkan status `Connecting`; nilai 0 pada layar tersebut tidak dianggap telemetry valid.
- VOTOL: pengguna mengonfirmasi adaptor Bluetooth Classic BT04-E. Model controller belum diketahui.
- FarDriver: model/varian belum diketahui.

## Tahap selanjutnya
1. Tambahkan Gradle Wrapper dan CI build.
2. Identifikasi UUID BLE, characteristic dan format frame JK/ANT.
3. Identifikasi model/firmware FarDriver serta transport yang benar.
4. Ambil capture serial BT04-E yang disinkronkan dengan nilai aplikasi vendor untuk membangun decoder VOTOL.
5. Normalisasi telemetry, validasi unit/checksum, lalu hitung remaining Wh dan range rolling dari konsumsi aktual.
6. Uji dua koneksi bersamaan pada HP Android target.

Lihat `docs_PROTOCOL_CAPTURE_GUIDE.md` untuk format capture yang dibutuhkan.
