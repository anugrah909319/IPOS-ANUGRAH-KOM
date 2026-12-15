ANUGRAH KOM POS - PAKET PEMBANGUNAN APK ANDROID

Isi:
- index.html dan www/index.html: aplikasi kasir offline.
- capacitor.config.json: identitas aplikasi Android.
- package.json: dependensi Capacitor.
- .github/workflows/buat-apk.yml: otomatis membangun APK melalui GitHub Actions.

CARA MEMBANGUN APK DENGAN HP ANDROID:
1. Ekstrak ZIP ini.
2. Unggah seluruh ISI folder proyek ke repository GitHub ANUGRAH-KOM-STORE- pada branch main. Pastikan folder .github/workflows ikut terunggah.
3. Buka repository GitHub > Actions.
4. Pilih workflow "Buat APK ANUGRAH KOM POS".
5. Tekan Run workflow jika belum berjalan otomatis.
6. Tunggu sampai status workflow hijau (Success).
7. Buka hasil workflow, cari bagian Artifacts, lalu unduh ANUGRAH-KOM-POS-APK.
8. Ekstrak hasil unduhan dan instal app-debug.apk di HP Android.

FITUR YANG SUDAH ADA:
- Dashboard omzet, laba kotor, stok, dan status servis.
- Data barang dengan harga beli/jual dan stok.
- Kasir, keranjang, pembayaran, kembalian, dan cetak struk.
- Riwayat transaksi dengan edit/hapus dan penyesuaian stok.
- Direktori servis terpisah dari stok barang dagangan.
- Data customer.
- Laporan bulanan dan tahunan, omzet, modal, laba kotor.
- Tambah/edit/hapus tahun laporan.
- Cadangkan dan pulihkan data JSON.

PENTING:
- Aplikasi menyimpan data lokal pada perangkat melalui penyimpanan WebView (localStorage).
- Tidak ada login multi-user atau sinkronisasi cloud; ini konfigurasi satu pemilik dan offline.
- Data aplikasi terikat pada perangkat dan instalasi. Jangan hapus data aplikasi atau uninstall sebelum membuat cadangan JSON.
- APK yang dihasilkan workflow ini adalah APK debug untuk pengujian/pemasangan langsung, bukan APK release bertanda tangan untuk Play Store.
- App ID dipertahankan sebagai id.anugrahkom.kasir agar identitas aplikasi tetap konsisten dengan proyek sebelumnya.
