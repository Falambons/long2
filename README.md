# long2

## Ringkasan Bug

Berdasarkan log diagnostik yang dicatat di `long2.text`, masalah paling mungkin berada pada paket aplikasi dan integrasi library native.

### Temuan utama

1. **Crash pada kontrol kanan atau Adhoc Roam (prioritas tinggi).** Log mencatat `UnsatisfiedLinkError` saat memanggil `RoamNativeBridge.nativeRoamStick()`. Library `libnfsu2_roam.so` dan `libroam_rs.so` tidak ditemukan, sehingga fungsi native yang dipanggil tidak tersedia.
2. **Versi kode Java dan library native utama tidak cocok (prioritas tinggi).** `libnfsu2_android.so` berhasil dimuat, tetapi implementasi beberapa fungsi JNI seperti `nativeSyncSettings`, `nativeRegion`, dan `nativeSpeedometerPosition` tidak tersedia. Log menyebut library perlu versi yang lebih baru; beberapa pengaturan atau fitur bisa gagal.
3. **Pemeriksaan `SPEED2.EXE` gagal.** Ukuran atau header file tidak sesuai dengan yang diharapkan aplikasi. File mungkin berbeda versi, berubah, atau tidak sesuai. Belum ada bukti bahwa ini penyebab langsung crash karena proses game tetap berjalan setelah pemeriksaan tersebut.

### Indikasi tambahan

- Aplikasi berulang kali gagal menyiapkan folder `Android/obb` dan `Android/data` pada penyimpanan eksternal. Perlu dipastikan lokasi data game dapat diakses; kaitannya dengan crash belum terkonfirmasi.
- `libperf_cores.so` dan `libgraphics_cache.so` tidak ditemukan. Log menunjukkan fallback untuk beberapa fungsi, sehingga ini bukan prioritas utama berdasarkan bukti saat ini.
- Catatan crash juga menunjukkan proses game keluar beberapa kali, tetapi status yang tercatat tidak cukup untuk menentukan penyebab lain secara mandiri.

### Kesimpulan dan prioritas tindak lanjut

Prioritas pertama adalah memastikan APK menyertakan library native untuk ABI `arm64-v8a` dan menyelaraskan versi library tersebut dengan deklarasi JNI di kode Java. Setelah itu, verifikasi file `SPEED2.EXE` dan akses ke folder data game. Ringkasan ini berdasarkan log yang tersedia, bukan pemeriksaan langsung terhadap kode sumber atau isi APK.