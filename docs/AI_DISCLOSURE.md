# Deklarasi Penggunaan AI

Isi satu baris setiap kali memakai AI, saat itu juga. Tulis jujur dan lengkap.

| Tanggal | Siapa | Alat | Tujuan | Contoh prompt | Bagian yang dipengaruhi |
|---|---|---|---|---|---|
| 2026-12-06 | Adam | Claude (asisten pemrograman) | Membuat draf diagram poin 3 dan kerangka repo; memeriksa kelengkapan dokumen poin 1 dan 2 | "buatkan diagram konteks, DFD level 1, ERD, use case sesuai ketentuan" | `docs/design/*`, struktur `backend/` dan `frontend/` |
| 2026-12-09 | Adam | Claude (asisten pemrograman) | Membuat pemindai komputer, dashboard Excel, ringkasan wawancara dari transkrip, jadwal lab dari foto, peringkat WP sementara, mesin WP (`services/wp.py`), skrip perbandingan model, draf PRD dan kontrak API | "lanjut pelatihan model backpropagation sama decision tree", "buatin prd dll dan api contract backend" | `tools/scan/*`, `UAS/Peringkat_SPK_WP_Sementara.xlsx`, `backend/app/services/wp.py`, `tools/model/*`, `docs/PRD.md`, `docs/API_CONTRACT.md` |
| 2026-12-13 | Narendra Rafi Firdousi | Copilot SDK in VS Code | Menampilkan deskripsi skala pada mode pengguna dan memvisualisasikan probabilitas prediksi | "Tampilkan deskripsi skala 1-5 di tiap pilihan dan probabilitas tiap kelas sebagai batang" | `frontend/src/pages/Prediksi.tsx` |
| 2026-12-13 | Narendra Rafi Firdousi | Copilot SDK in VS Code | Menambahkan riwayat prediksi yang dibatasi untuk admin dan pimpinan | "Buat halaman riwayat prediksi dari GET /prediksi/log, hanya untuk admin dan pimpinan" | `frontend/src/App.tsx`, `frontend/src/components/Layout.tsx`, `frontend/src/pages/RiwayatPrediksi.tsx` |
| 2026-12-13 | Narendra Rafi Firdousi | Copilot SDK in VS Code | Membandingkan metrik model untuk tiap split dan menandai prediksi benar pada confusion matrix | "Buat tabel perbandingan Decision Tree vs backpropagation pada split 70:30 dan 80:20, serta tandai sel benar pada confusion matrix" | `frontend/src/pages/Model.tsx` |
| 2026-12-13 | Narendra Rafi Firdousi | Copilot SDK in VS Code | Menyusun dua skenario UAT dengan hasil aktual kosong | "Siapkan 2 skenario UAT bagian saya dalam bentuk tabel kosong (langkah dan hasil yang diharapkan); hasil aktual saya isi sendiri" | `docs/UAT_Narendra.md` |
