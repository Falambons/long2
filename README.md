# NFSU2 Revived - Diagnostik Log1

## Kesimpulan

Log live `log1` menunjukkan aplikasi dapat berjalan, merender lebih dari 54.000 frame, memanggil server `/players`, dan menjalankan Adhoc Roam. Sebagian besar sesi tidak menunjukkan `FATAL EXCEPTION` atau crash native. Yang masih wajib diperbaiki adalah paket/library native yang tidak sinkron dan kegagalan penyiapan folder eksternal yang berulang.

## Prioritas wajib diperbaiki

### P0 - Sinkronkan API Java dengan library native

- **Paket JNI tidak lengkap atau versi berbeda.** `libnfsu2_android.so` berhasil dimuat, tetapi fungsi berikut dilaporkan `No implementation found`:
  - `nativeSyncSettings`
  - `nativeRegion`
  - `nativeSpeedometerPosition`
  - `nativeShouldUseLocalBridge`
  - `nativeFormatMac`
  - `nativeFormatOverlayText` pada log diagnostik sebelumnya
- **Tindakan wajib:** pastikan semua deklarasi JNI memiliki implementasi ekspor yang cocok pada ABI `arm64-v8a`, lalu satukan versi Java/loader/native dalam satu build. Jangan memuat library lama atau library opsional yang mengandung subset simbol berbeda.
- **Verifikasi:** catat `No implementation found` dan `dlopen failed` harus hilang setelah peluncuran, lalu uji pengaturan, speedometer, region, overlay, dan Adhoc Roam.

### P0 - Pastikan library Roam tersedia dan konsisten

- `libnfsu2_roam.so` berhasil dimuat pada sesi ini dan Adhoc Roam dapat memakai mode WebSocket Virtual Switch (WSS).
- Sebaliknya, `libroam_rs.so` berulang kali gagal dimuat. Fungsi native Roam juga sebagian tidak tersedia meski WebSocket bridge masih berjalan.
- **Tindakan wajib:** tentukan satu jalur Roam resmi. Jika `libroam_rs.so` diperlukan, sertakan untuk `arm64-v8a`; jika tidak, hapus panggilan loader dan deklarasi native yang tidak didukung agar aplikasi tidak memberi status palsu.
- **Verifikasi:** ulangi fungsi konfigurasi room, mode ghost, identitas MAC, dan control right-stick tanpa `UnsatisfiedLinkError` atau error “No implementation found”.

### P1 - Perbaiki penciptaan/akses folder eksternal

- Peringatan berikut muncul sangat sering:
  - `/storage/<volume>/Android/obb/io.mininxd.nfsu2`
  - `/storage/<volume>/Android/data/io.mininxd.nfsu2/files`
- Kode Android adalah `ServiceSpecificException` dengan kode `-5`.
- **Tindakan wajib:** jangan menganggap folder Android/data atau OBB selalu tersedia. Implementasikan fallback ke direktori aplikasi yang dapat ditulisi, terutama `/data/user/0/io.mininxd.nfsu2`, lalu tangani kegagalan pembuatan folder secara sekali dan tampilkan status yang jelas.
- **Verifikasi:** uji penyimpanan internal, kartu SD/volume sekunder bila tersedia, penolakan izin, pencabutan media, dan ulang peluncuran.

### P1 - Audit library native pendukung

- `libgame_core.so`, `libgraphics_cache.so`, `libperf_cores.so`, dan `libroam_rs.so` tidak ditemukan pada beberapa tahap startup.
- Ada fallback Java atau companion library, misalnya `libnfsu2_roam.so` dipakai untuk affinity/performance, tetapi ketergantungan tidak konsisten.
- **Tindakan wajib:** keluarkan daftar semua native library yang benar-benar dibutuhkan dan library opsional. Sumberkan setiap `.so` ke satu paket ABI, hapus paket stub, atau tambahkan fallback yang eksplisit untuk fitur yang tidak tersedia.
- **Verifikasi:** lakukan pemeriksaan startup dan nyatakan library mana yang dimuat, fallback mana yang dipakai, serta mana yang wajib untuk fitur tertentu.

### P1 - Hilangkan penggunaan hidden API refresh rate

- Log memperlihatkan refleksi field `WindowManager$LayoutParams.preferredMinDisplayRefreshRate` ditolak pada `TargetSdkVersion=35`.
- **Tindakan wajib:** ganti dengan API publik atau parameter platform yang didukung; jangan bergantung pada hidden API yang dipaksa lewat mode test.
- **Verifikasi:** uji Android 14/API 34 dan build target SDK 35 tanpa hiddenapi warning.

### P2 - Pastikan lifecycle activity stabil

- Sesi menutup `GameActivity`, kembali ke `LauncherActivity`, kemudian memulai proses `:game` baru.
- Ini bukan bukti crash native dan transaksi tampaknya berasal dari aksi close/restart. Namun, lifecycle perlu diperiksa agar semua bridge dan socket benar-benar berhenti.
- **Tindakan wajib:** pastikan `onPause`, `onDestroy`, stop Adhoc Roam, LocalOnlineBridge, dan thread network selesai sebelum process/activity baru dibuat.
- **Verifikasi:** uji close, relaunch, rotate/background, serta beralih aplikasi berulang kali; pastikan tidak ada proses lama atau port bridge yang tersisa.

### P2 - Bersihkan atau dokumentasikan error SELinux/vendor yang tidak fatal

- Ada penolakan `execstack` dan pembacaan `vendor_displayfeature_prop`; event ini belum terbukti menyebabkan crash.
- **Tindakan wajib:** hapus kebutuhan executable stack. Untuk vendor property, gunakan fallback jika akses ditolak dan jangan jadikan gagal startup.
- **Verifikasi:** ulangi logcat setelah startup dan bedakan warning sistem dari error aplikasi.

## Yang tidak terbukti sebagai bug P0

- Tidak ada `FATAL EXCEPTION` atau `UnsatisfiedLinkError: nativeRoamStick` yang terlihat pada cuplikan `log1`.
- Perhitungan “Presented frames” terus bertambah, sehingga sesi tampak merender dan berjalan meskipun ada warning/error JNI.
- Server `/players` dan polling peer Adhoc berhasil merespons pada sesi live.
- Peringatan MIUI, swap OpenGL, dan ForceDark bukan bukti langsung penyebab crash.

## Urutan implementasi yang disarankan

1. Sinkronkan seluruh simbol JNI dengan `libnfsu2_android.so` dan `libnfsu2_roam.so` untuk ABI `arm64-v8a`.
2. Hilangkan `dlopen` library yang tidak dibundel atau sertakan semua library pendukung yang memang diperlukan.
3. Ganti pemrosesan folder eksternal dengan fallback yang aman dan validasi penulisan data.
4. Ganti penggunaan hidden refresh-rate API dengan API publik.
5. Tambahkan cleanup lifecycle yang deterministik untuk Roam, network bridge, dan native resources.
6. Jalankan tes ulang dan pastikan tidak ada `FATAL EXCEPTION`, `No implementation found`, atau kegagalan `dlopen` pada jalur startup utama.

## Kriteria selesai

- APK hanya memuat satu set native library yang lengkap dan sinkron.
- Fungsi JNI kritis memiliki implementasi atau tidak dipanggil sama sekali.
- Peluncuran, restart, close/relaunch, background, dan penggunaan Adhoc Roam tetap stabil.
- Penyimpanan game dapat ditulis dengan internal storage atau memilih volume yang benar.
- Tidak ada crash, dangling process, atau port bridge yang tersisa.
