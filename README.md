# Gym Log

Aplikasi pencatat gym (PWA) untuk iPhone. Data utama disimpan di perangkat, salinannya otomatis dikirim ke Google Sheets.

## 1. Siapkan Google Sheets (±10 menit)
1. Buat spreadsheet baru di Google Sheets, beri nama "Gym Log".
2. Menu **Extensions → Apps Script**. Hapus isi file, tempel seluruh isi `apps-script/Code.gs`.
3. Ganti `GANTI-DENGAN-TOKEN-RAHASIA` dengan kata sandi acak panjang buatanmu (catat, nanti dipakai di app).
4. Klik **Deploy → New deployment → Web app**. Execute as: **Me**. Who has access: **Anyone**. Deploy lalu izinkan akses.
5. Salin **Web app URL** yang berakhiran `/exec`.

Sheet "Log" dan "State" dibuat otomatis saat sesi pertama dikirim. "Log" berisi satu baris per set (tanggal, week, cabang, hari, gerakan, set, beban, reps, catatan). Jangan ubah sheet "State", itu data yang dipakai app.

Catatan keamanan: URL dan token berfungsi seperti kata sandi. Jangan dibagikan atau ditaruh di GitHub.

## 2. Taruh di GitHub Pages
1. Buat repository baru di GitHub, misalnya `gym-log` (public agar Pages gratis).
2. Unggah isi folder ini: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-*.png`, `README.md`. Folder `apps-script` boleh tidak diunggah.
3. **Settings → Pages → Branch: main, folder: / (root) → Save.**
4. Tunggu satu-dua menit, alamat app: `https://NAMAKAMU.github.io/gym-log/`.

## 3. Pasang di iPhone
1. Buka alamat itu di **Safari** (bukan di aplikasi lain).
2. Tombol Share → **Add to Home Screen**.
3. Buka dari ikon baru di Home Screen. Buka sekali saat online supaya tersimpan untuk offline.
4. Di app, buka bagian **Data dan cadangan**, isi URL Apps Script dan token, lalu **Simpan dan sinkron**. Ini cukup sekali per perangkat.

## Cara kerja
- Selesai sesi → data masuk antrean dan dikirim ke Sheets begitu ada koneksi.
- Saat app dibuka, beban dan riwayat terbaru ditarik dari Sheets kalau lebih baru.
- iOS bisa menghapus data situs yang lama tidak dipakai. Karena itu salinan di Sheets penting. Tombol **Salin cadangan** tetap tersedia.

## Memperbarui app
Ganti `index.html` di GitHub. Buka app dua kali (versi baru dimuat pada pembukaan kedua).

## Nutrisi dan suplemen di Google Sheets
Ringkasan harian (kalori, protein, karbo, lemak, suplemen yang diminum, daftar makanan) dikirim ke sheet "Nutrisi", satu baris per tanggal. Agar ini jalan, `Code.gs` di Apps Script harus versi terbaru (ada fungsi `days_`), lalu **Deploy → Manage deployments → Edit → Version: New version → Deploy**. Foto hanya disimpan di perangkat dan tidak ikut dikirim.

## Fitur AI (opsional)
Estimasi kalori dari foto atau teks, ringkasan di dashboard, dan chat tanya jawab memakai API Anthropic lewat Apps Script. Kunci API tidak pernah ada di app atau di GitHub.
1. Buat API key di console.anthropic.com (biaya dibayar per pemakaian, terpisah dari langganan Claude).
2. Di Apps Script: **Project Settings (ikon roda gigi) → Script properties → Add script property**. Nama: `ANTHROPIC_KEY`, nilai: API key-mu.
3. Pakai `Code.gs` versi terbaru, deploy **New version**.
4. Batas pemakaian harian diatur oleh `DAILY_LIMIT` di `Code.gs` (bawaan 80 panggilan per hari).
Data yang dikirim ke AI: foto atau nama makanan, ringkasan asupan dan latihan beberapa hari terakhir, dan pertanyaanmu. Jawaban AI hanya perkiraan dan panduan umum, bukan diagnosis.

## Tidur dan kalori terbakar dari Apple Watch (Health Auto Export)
Apple Health tidak bisa dibaca langsung oleh app web, jadi datanya dikirim oleh aplikasi Health Auto Export (fitur Premium) ke Apps Script-mu.
1. Pakai `Code.gs` versi terbaru, lalu deploy **New version**.
2. Di Health Auto Export: **Automations → tambah → REST API**.
3. **URL:** `URL_EXEC_KAMU?src=health&token=TOKEN_KAMU` (token sama dengan di Code.gs). Apps Script tidak bisa membaca header, jadi token harus ada di URL.
4. **Data type:** Health Metrics. Pilih metrik: **Active Energy**, **Resting/Basal Energy**, dan **Sleep Analysis**.
5. **Format:** JSON. **Export version:** v2. **Period:** Previous 7 Days. **Sync:** tiap 1 jam. Batch requests: nonaktif.
6. Aktifkan automation lalu jalankan sekali manual. Sheet **Kesehatan** akan muncul (satu baris per tanggal), dan sheet **Mentah** menyimpan kiriman terakhir untuk pengecekan.
7. Di app, buka **Data dan cadangan → Sinkron sekarang**. Kartu tidur dan kalori muncul di Dashboard, dan kalori terbakar muncul di Nutrisi.

Data tidur dan kalori hari berjalan belum final sampai hari berakhir. Nilai di sheet hanya naik atau tetap, sehingga kiriman ulang tidak menggandakan angka.

## Profil dan komposisi tubuh
Tab **Tubuh** menyimpan tanggal lahir, tinggi, dan hasil pengukuran (berat, lemak tubuh, otot rangka, massa lemak, lemak visceral, BMR, air tubuh) dari scan FTL, rumah sakit, atau timbangan. Pengukuran dikirim ke sheet **Tubuh** di Google Sheets (satu baris per tanggal dan sumber). Perlu `Code.gs` versi terbaru. Riwayat bisa diimpor sekaligus lewat **Impor dari JSON**.
