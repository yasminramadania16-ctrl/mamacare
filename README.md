# MamaCare – Personal Health Tracker

Aplikasi web sederhana untuk mencatat hasil cek gula darah, asam urat, kolesterol, dan tekanan darah.

- Tanpa login dan tanpa install. Bisa dipasang di layar utama HP.
- Semua data kesehatan disimpan di browser HP pengguna (localStorage). Repository ini hanya berisi kode aplikasi, tidak berisi data kesehatan.
- Tidak memakai analytics, tracking, atau server. Cadangan dibuat sebagai file `MamaCare-backup-YYYY-MM-DD.json` yang disimpan sendiri oleh pengguna.
- File cadangan versi 4 berisi semua data asli: pemeriksaan, obat, anggota keluarga, jadwal dan riwayat kontrol, keluhan, pertanyaan, dan checklist. File cadangan versi lama tetap bisa dipulihkan. Data mode uji coba tidak pernah ikut dicadangkan.
- Bukan alat diagnosis. Hasil catatan sebaiknya didiskusikan dengan dokter.

## Isi folder

| File | Fungsi |
| --- | --- |
| `index.html` | Seluruh aplikasi |
| `manifest.webmanifest` | Nama dan ikon untuk Add to Home Screen |
| `sw.js` | Menyimpan file aplikasi agar bisa dibuka tanpa internet |
| `icons/` | Ikon aplikasi |
