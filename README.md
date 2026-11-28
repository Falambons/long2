# long2

## Pembaruan Analisis `log3` (29 Nov 2026)

Tes peluncuran terbaru menunjukkan aplikasi berhasil masuk ke `GameActivity` dan proses masih berjalan (PID `8709`) setelah sekitar 8 detik. Log tidak menampilkan `FATAL EXCEPTION` atau error `nativeRoamStick`; server `/players` berhasil merespons dan Adhoc Roam terus menerima pembaruan peer. Jadi, crash Roam yang tercatat sebelumnya **tidak terulang dalam tes singkat ini**, tetapi belum cukup untuk menyatakan masalahnya sudah sepenuhnya teratasi.

### Bug yang masih terlihat

1. **JNI `DiagnosticOverlay` tidak tersedia.** `nativeFormatOverlayText()` berulang kali mengeluarkan pesan “No implementation found”. Kemungkinan diagnostik overlay tidak dapat dirender atau diperbarui. Karena error berulang tanpa menghentikan proses, ini tampaknya tidak fatal pada sesi tersebut.
2. **JNI posisi speedometer tidak tersedia.** `nativeSpeedometerPosition(int)` gagal dan log menyatakan `libnfsu2_android.so` perlu versi lebih baru. Posisi speedometer kemungkinan tidak bisa diatur melalui fitur ini.
3. **Akses folder data eksternal masih gagal.** Peringatan `Failed to ensure .../Android/data/.../files` dengan kode `-5` muncul berulang kali. Perlu dipastikan apakah penyimpanan yang dipilih memang bisa ditulisi dan apakah kegagalan ini memengaruhi penyimpanan data game.

### Status temuan dari log sebelumnya

- **Crash kontrol kanan/Adhoc Roam:** tidak terlihat terulang pada potongan log terbaru; proses tetap hidup dan layanan online merespons. Uji interaksi kontrol kanan secara langsung masih diperlukan.
- **Ketidakcocokan JNI/library native:** masih terindikasi, setidaknya untuk `DiagnosticOverlay` dan speedometer.
- **`SPEED2.EXE` mismatch:** `log3` tidak memberi konfirmasi baru tentang pemeriksaan ini, jadi statusnya belum diketahui.
- **Library pendukung opsional:** `log3` yang tersedia tidak cukup untuk menyimpulkan apakah seluruh library pendukung sudah tersedia.

**Kesimpulan terbaru:** aplikasi kini berhasil melewati peluncuran awal pada satu tes, tetapi ada JNI yang belum sinkron dan akses folder data yang perlu diperiksa. Verifikasi berikutnya: uji kontrol kanan/Adhoc Roam selama sesi lebih lama, cek fitur overlay dan speedometer, lalu pastikan jalur data game dapat ditulis.

## Ringkasan Bug

Bagian ini merangkum temuan dari log awal `long2.text` (28 Nov 2026). Status terbaru setelah tes `log3` dicatat di bagian atas.

### Temuan pada log awal

1. **Crash pada kontrol kanan atau Adhoc Roam.** Log awal mencatat `UnsatisfiedLinkError` saat memanggil `RoamNativeBridge.nativeRoamStick()`. Library `libnfsu2_roam.so` dan `libroam_rs.so` tidak ditemukan. Crash ini belum terulang dalam tes singkat pada `log3`.
2. **Ketidakcocokan kode Java dan library native.** `libnfsu2_android.so` berhasil dimuat, tetapi implementasi beberapa fungsi JNI seperti `nativeSyncSettings`, `nativeRegion`, dan `nativeSpeedometerPosition` tidak tersedia. Log `log3` juga mengonfirmasi JNI speedometer yang belum tersedia, serta menemukan masalah JNI pada `DiagnosticOverlay`.
3. **Pemeriksaan `SPEED2.EXE` gagal.** Ukuran atau header file tidak sesuai dengan yang diharapkan pada log awal. `log3` tidak memberi konfirmasi baru, sehingga status masalah ini belum diketahui.

### Indikasi tambahan pada log awal

- Aplikasi berulang kali gagal menyiapkan folder `Android/obb` dan `Android/data` pada penyimpanan eksternal. Perlu dipastikan lokasi data game dapat diakses; kaitannya dengan crash belum terkonfirmasi.
- `libperf_cores.so` dan `libgraphics_cache.so` tidak ditemukan. Log menunjukkan fallback untuk beberapa fungsi, sehingga ini bukan prioritas utama berdasarkan bukti saat ini.
- Catatan crash juga menunjukkan proses game keluar beberapa kali, tetapi status yang tercatat tidak cukup untuk menentukan penyebab lain secara mandiri.

### Kesimpulan pada log awal

Temuan saat itu mengarah pada kemungkinan ketidakcocokan atau kekurangan library native untuk ABI `arm64-v8a`. Kesimpulan ini berasal dari log diagnostik dan belum diverifikasi melalui pemeriksaan kode sumber atau isi APK.