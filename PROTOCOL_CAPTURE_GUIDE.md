# EV RAPTOR — panduan pengambilan data protokol

Decoder tidak boleh dibuat hanya dari nama merek atau screenshot UI. Ambil data mentah dari perangkat milik sendiri dengan aplikasi vendor, lalu cocokkan perubahan satu variabel pada satu waktu.

## JK BMS / ANT BMS (BLE)
1. Catat nama perangkat BLE, alamat yang ditampilkan Android (jangan dipublikasikan), model BMS, versi hardware/firmware, jumlah sel seri, kimia sel, kapasitas Ah.
2. Catat service UUID dan characteristic UUID yang dipakai aplikasi vendor (read/notify/write). Simpan capture advertisement dan notifikasi dalam file lokal.
3. Saat kendaraan diam, rekam beberapa frame; lalu ubah satu keadaan aman (mis. nyalakan lampu) dan rekam lagi. Jangan mengubah proteksi atau MOS untuk eksperimen.
4. Untuk tiap frame, catat timestamp, panjang byte, HEX, checksum bila diketahui, serta nilai yang terlihat di aplikasi vendor pada waktu yang sama.
5. Ulangi untuk arus charge/discharge ringan dan suhu hanya bila aman. Jangan membuat arus tinggi khusus untuk pengujian.

## FarDriver / VOTOL BT04-E
1. Catat model controller dari label fisik, nomor hardware, firmware, aplikasi vendor dan mode radio yang dipilih.
2. Catat apakah Android melihat BLE GATT atau Bluetooth Classic RFCOMM/SPP. Untuk BT04-E pengguna memilih Bluetooth Classic; koneksi SPP yang terbuka belum membuktikan framing/protokol cocok.
3. Rekam byte mentah saat aplikasi vendor tersambung dan tampilkan waktu serta nilai RPM, tegangan, arus, suhu, throttle dan fault yang terlihat bersamaan.
4. Jangan mengirim byte/perintah yang belum diketahui. Jangan mencoba fungsi remote, gear, regen, parameter, atau unlock.
5. Berikan capture pendek yang mencakup kondisi diam dan perubahan ringan yang aman. Hapus alamat Bluetooth, serial number, dan data pribadi sebelum dibagikan.

## Format berkas yang membantu
- `device_info.txt`: model, firmware, jumlah sel, kapasitas, kimia, mode koneksi.
- `ble_services.txt`: UUID service/characteristic dan properti read/notify.
- `capture.csv`: timestamp, device, direction, length, hex, nilai pembanding aplikasi vendor.
- `screenshots/`: screenshot pada timestamp yang sama.

Decoder baru dianggap tervalidasi setelah checksum, skala, endian, sign, satuan, batas nilai, dan konsistensi terhadap alat vendor diuji pada beberapa sesi. Jangan mengandalkan satu frame.
