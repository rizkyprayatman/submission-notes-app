# Notes App — Submission Kelas

Project ini dibuat sebagai submission untuk kelas "Belajar Fundamental Front-End Web Development" di Dicoding.

Kursus: Belajar Fundamental Front-End Web Development
Link kursus: https://www.dicoding.com/academies/163

## Deskripsi

Proyek ini adalah aplikasi catatan sederhana yang dibuat untuk memenuhi tugas/penilaian pada kelas Dicoding di atas. Aplikasi menggunakan HTML, CSS, dan vanilla JavaScript, serta dikemas dengan Webpack.

## Fitur (ringkasan)

- Menampilkan daftar catatan (komponen `noteCard`)
- Menambahkan catatan baru (komponen `createNoteForm`)
- Indikator pemuatan (komponen `loadingIndicator`)
- Header aplikasi (komponen `headerBar`)
- Interaksi dengan API lokal melalui `api/notesApi.js`

Catatan: fitur lengkap dan kondisi implementasi ada di kode sumber pada folder `src/`.

## Struktur proyek

- `index.html` — entry HTML
- `package.json` — skrip dan dependensi
- `webpack.*.js` — konfigurasi build
- `src/`
	- `main.js` — entry JS
	- `style.css` — styling utama
	- `api/notesApi.js` — modul API untuk catatan
	- `components/`
		- `createNoteForm.js`
		- `headerBar.js`
		- `loadingIndicator.js`
		- `noteCard.js`

## Cara Menjalankan (lokal)

Prasyarat: Node.js dan npm terinstal.

Jalankan perintah berikut di PowerShell pada root proyek:

```powershell
npm install
npm run dev
```

Untuk membangun versi produksi:

```powershell
npm run build
```

## Catatan

- Proyek ini dibuat khusus sebagai bahan submission untuk kursus Dicoding.