# EV RAPTOR MAKASSAR — Smart EV Instrument Android starter

Versi: 0.4.0-classic-spp-preview  
Package: `id.smartev.instrument`  
Target awal: Android landscape, layar instrumen kendaraan.

## Referensi perangkat dari screenshot pengguna

- JK BMS: layar menunjukkan kapasitas terpasang 110 Ah, sisa 79.8 Ah, SOC 73%, pack 83.70 V, arus 0.00 A, suhu CMOS 31.0 °C, serta data sel sekitar 3.984–3.986 V untuk sel yang terlihat. Label kapasitas perangkat harus dibaca dari BMS, bukan dipaksa menjadi 30 Ah.
- ANT BMS: screenshot menunjukkan halaman proteksi/peringatan, suhu MOS/balance, dan daftar tegangan unit. Beberapa angka unit pada screenshot terlihat sangat rendah (sekitar 0.8–2.2 V); aplikasi harus menandai nilai anomali dan tidak menganggapnya sebagai data pack valid sebelum protokol, konfigurasi jumlah seri, dan status komunikasi diverifikasi.
- FarDriver: screenshot graph/dashboard menampilkan daya, RPM, kapasitas baterai, suhu MOS/motor, tegangan, arus, throttle, phase current, fault, dan status koneksi.
- VOTOL: screenshot live dashboard menampilkan RPM, tegangan, arus, suhu controller/external, gear/status, diagnostic fault, serta fungsi remote. Tahap awal aplikasi ini hanya membaca data; tidak mengirim perintah remote atau mengubah parameter.
- Logo EV RAPTOR yang diberikan pengguna sudah disertakan pada aset aplikasi.

## Yang sudah ada pada starter ini
- Kerangka proyek Android native Kotlin + Jetpack Compose.
- UI dashboard landscape: GPS speed placeholder, trip, panel baterai, panel controller.
- Pengaturan awal baterai 72 V / 30 Ah dan konsumsi Wh/km.
- Pemindaian BLE dan dua slot koneksi GATT terpisah (BMS dan controller).
- Transport Bluetooth Classic RFCOMM/SPP untuk VOTOL BT04-E: daftar perangkat yang sudah dipasangkan, koneksi serial, penghitung byte masuk, dan tampilan cuplikan HEX mentah.
- Status koneksi perangkat; angka telemetri yang belum terhubung tetap `--` agar tidak menampilkan data palsu.

## Yang belum selesai (penting)
Ini **belum APK final dan belum boleh dipakai sebagai speedometer/alat keselamatan**.
- Parser JK BMS dan ANT BMS belum dipasang pada transport Android.
- Parser FarDriver dan VOTOL belum dipasang; variasi modul Bluetooth, firmware, dan tipe controller harus diidentifikasi.
- VOTOL BT04-E sekarang memiliki transport SPP dasar. Ini hanya membuktikan jalur byte serial dapat dibuka; belum membuktikan format paket/telemetri VOTOL. UUID SPP standar dipakai sebagai percobaan awal, dan mungkin perlu UUID vendor yang benar.
- GPS Android, filter akurasi, odometer persisten, alarm, dan penghitungan range berbasis data real belum diimplementasikan.
- Build APK belum dijalankan di lingkungan ini karena Android SDK/Gradle build toolchain tidak tersedia.

## Arsitektur integrasi yang dituju
- Jalur BMS: `BmsProtocolAdapter` -> JK / ANT.
- Jalur controller: `ControllerProtocolAdapter` -> FarDriver / VOTOL.
- Dashboard menerima satu model telemetry yang dinormalisasi.
- Dua koneksi harus independen. Beberapa BMS dapat membatasi jumlah klien BLE; keberhasilan koneksi simultan harus dites dengan perangkat nyata.
- Default integrasi read-only. Jangan mengirim perintah ubah parameter controller/BMS pada tahap awal.

## Data yang ditargetkan
BMS: pack voltage/current/power, SOC, remaining Ah/Wh, cell min/max/delta, per-cell voltage, temperatures, charge/discharge MOS, balancing, protection flags, firmware/model.
Controller: RPM, DC voltage/current/power, phase current (jika tersedia), motor/controller temperature, gear/mode, fault flags.
GPS: speed over ground, accuracy, trip distance, odometer, moving average.

## Perhitungan range
Estimasi awal yang aman memakai energi usable:
`remaining_Wh = nominal_or_measured_voltage * remaining_Ah`
`range_km = remaining_Wh / rolling_Wh_per_km`

Implementasi final sebaiknya mengintegrasikan energi keluar (Wh) dari BMS/controller dan memperbarui konsumsi rolling berdasarkan jarak GPS. Jangan menganggap 72 V sebagai tegangan aktual konstan; tegangan nominal dan tegangan pack sesaat adalah besaran berbeda.

## Build
Buka folder ini di Android Studio (JDK 17), tunggu Gradle sync, lalu:
`./gradlew assembleDebug`
APK debug jika build berhasil:
`app/build/outputs/apk/debug/app-debug.apk`

## Referensi teknis awal
- JK BMS BLE protocol notes: https://github.com/syssi/esphome-jk-bms
- ANT BMS BLE protocol (new 7E A1 + legacy): https://github.com/yosle/ant-bms-ble
- FarDriver BLE reverse engineering notes: https://github.com/theabstractpyro/fardriver-reverse-engineering
- VOTOL reverse engineering notes: https://github.com/bananu7/votol
- VOTOL mobile Bluetooth manual overview: https://manuals.plus/ae/1005009242233822

Referensi tersebut bukan jaminan semua revisi hardware/firmware kompatibel. Setiap decoder perlu diuji terhadap perangkat sebenarnya.


## Konfigurasi baterai dan validasi data
Nilai 72 V / 30 Ah adalah preset awal, bukan asumsi permanen. Screenshot JK BMS yang diberikan memperlihatkan 110 Ah dan 79.8 Ah tersisa, sehingga UI final perlu menampilkan kapasitas aktual dari BMS ketika protokolnya berhasil didekode, serta memberi pilihan override manual. Tegangan pack 83.70 V adalah pembacaan sesaat dan tidak boleh dipakai sebagai tegangan nominal.


## Temuan tambahan dari screenshot koneksi (pengguna)
- ANT BMS: halaman status menampilkan `Run_Time: Connecting`, tombol `DeviceList` dan `ScanCodeConnect`. Saat screenshot diambil, nilai pack masih 0 V / 0 A / 0 Ah dan SOC 0%; ini menunjukkan belum ada telemetri valid. Alur aplikasi perlu menyediakan pemilihan perangkat dari daftar dan verifikasi bahwa frame data benar-benar diterima sebelum menandai BMS online.
- Halaman komunikasi controller yang lain menampilkan `Received Frames: 0` dan beberapa ID perangkat berawalan `JSWX...`. ID tersebut dicatat sebagai kandidat identifier hasil scan, bukan dianggap alamat/protokol yang sudah terkonfirmasi.
- Halaman pencarian Bluetooth menampilkan pemindaian perangkat, tetapi screenshot tidak memperlihatkan perangkat terpilih atau hasil koneksi.
- Halaman koneksi controller dengan `VERSION: 13.0` secara eksplisit memilih `BLUETOOTH CLASSIC`, dengan adaptor bernama `BT04-E` dan tombol `Sync / Connect to MCU` lalu `OPEN`. Ini berbeda dari BLE GATT. Implementasi final harus mendukung jalur Bluetooth Classic SPP/serial jika adaptor/controller benar-benar menyediakan profil tersebut, terpisah dari koneksi BLE BMS.
- Alur pairing harus membedakan BLE GATT dan Bluetooth Classic RFCOMM/SPP; jangan memaksa semua perangkat melalui BLE. Perlu uji service UUID/characteristic untuk BLE dan UUID/baud/framing/packet format untuk serial bridge sesuai dokumentasi atau capture yang sah.
- Screenshot tidak cukup untuk memastikan apakah halaman Bluetooth Classic tersebut milik FarDriver atau VOTOL. Identitas merek/model perlu dikonfirmasi dari label aplikasi/controller dan data perangkat yang berhasil tersambung.


## Update v0.4 — VOTOL BT04-E Bluetooth Classic
Konfigurasi pengguna dikonfirmasi: adaptor Bluetooth Classic BT04-E dipakai untuk VOTOL; model controller belum diketahui. Versi ini menambahkan `BluetoothClassicManager` dengan fitur:
- daftar perangkat Bluetooth Classic yang sudah dipasangkan di Android;
- koneksi RFCOMM menggunakan UUID SPP standar `00001101-0000-1000-8000-00805F9B34FB`;
- pembacaan byte serial, jumlah byte diterima, dan cuplikan HEX mentah;
- pemutusan koneksi dan status transport.

Batasan penting: tidak ada perintah konfigurasi/remote yang dikirim. Tidak ada RPM/tegangan/arus yang ditebak dari byte mentah. Untuk membuat decoder VOTOL, diperlukan capture serial saat aplikasi resmi BT04-E terhubung dan data berubah, plus identifikasi label/model controller atau firmware. Jika koneksi SPP standar gagal, UUID/urutan koneksi vendor harus diverifikasi.
