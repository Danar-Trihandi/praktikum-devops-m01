# Blameless Postmortem - Insiden Kegagalan Deployment Manual

## Ringkasan Insiden
Pada simulasi deployment manual (JOB 2), aplikasi Sentra gagal dijalankan di lingkungan Operations pada percobaan pertama karena berkas dependensi tidak ikut diserahkan.

## Kronologi (timeline)
- 11:10 WIB - Dev menyerahkan folder serah-terima berisi src/ dan HANDOVER.md.
- 11:12 WIB - Ops mencoba menjalankan python3 src/app.py.
- 11:13 WIB - Terjadi ModuleNotFoundError: No module named 'flask'.
- 11:14 WIB - Ops mencari dependensi secara manual.
- 11:16 WIB - Aplikasi akhirnya berjalan setelah 2 kali percobaan gagal.

## Dampak (waktu terbuang, jumlah kegagalan)
- Lead Time manual: 6 menit (11:10 sampai 11:16).
- Jumlah kegagalan: 2 kali percobaan eksekusi.
- Pada Value Stream Map, tahap serah-terima artefak menyumbang 22 menit waktu tunggu dengan %C/A hanya 10%.

## Akar Masalah pada SISTEM (bukan pada orang)
- Tidak ada mekanisme validasi kelengkapan berkas dan dependensi sebelum artefak diserahkan.
- Prosedur deployment bergantung pada dokumen teks manual (HANDOVER.md) yang mudah salah tafsir dan kurang presisi.
- Tidak ada isolasi lingkungan otomatis (virtual environment) pada alur serah-terima.

## Tindakan Perbaikan (action items) + penanggung jawab peran
1. [Dev dan Ops] Membuat skrip setup.sh yang menangani prasyarat, venv, instalasi dependensi, dan health check secara otomatis.
2. [Dev] Mengunci versi dependensi pada requirements.txt.
3. [Dev] Menambahkan .gitignore agar berkas lokal tidak ikut ter-commit.

## Pelajaran yang Diambil
Ketergantungan pada instruksi manual menghasilkan proses yang tidak stabil. Otomasi alur kerja (The First Way) membuat deployment dapat diulang dan lebih andal.
