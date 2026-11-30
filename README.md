# Sistem Informasi Peminjaman Aula Graha

Rancang Bangun Sistem Informasi Peminjaman Aula Graha Universitas Sapta Mandiri Berbasis Web.

Tugas UTS Rekayasa Perangkat Lunak (RPL) — Kelompok 2, Kelas A6, Ilmu Komputer, Universitas Sapta Mandiri.
Dosen pengampu: Bambang Abdi Setiawan, S.Kom., M.Kom.

## Tentang repositori ini

Repositori ini berisi **prototipe** aplikasi web peminjaman Aula Graha, dibuat
sebagai bukti konsep untuk UTS RPL. Prototipe ini **bukan** implementasi PHP
dan MySQL penuh: seluruh aplikasi berjalan di peramban dengan HTML, CSS,
dan JavaScript, dan datanya disimpan di `localStorage` peramban.

PHP dan MySQL adalah **rancangan untuk implementasi penuh**, sebagaimana
dijelaskan pada Bab 4.5 dan Bab 6 laporan proyek.

## Cara menjalankan

Tidak perlu server. Buka file `peminjaman-aula-graha.html` di peramban
(klik dua kali, atau seret ke jendela peramban).

## Akun demo

| Peran | Email | Kata sandi |
|---|---|---|
| Mahasiswa | `mahasiswa@demo` | `demo123` |
| Admin | `admin@demo` | `demo123` |

Panel akun demo muncul setelah mengetuk/mengeklik teks footer 5 kali.

## Fitur

- Mahasiswa mengajukan peminjaman aula (nama kegiatan, tanggal, jam, jumlah peserta, penanggung jawab, nomor WA, keperluan).
- Mahasiswa melihat riwayat dan status pengajuan (Menunggu / Disetujui / Ditolak).
- Admin menyetujui atau menolak pengajuan (penolakan wajib disertai catatan).
- Admin mengelola jadwal aula dan melihat rekap data peminjaman.
- Sistem menolak pengajuan yang bentrok dengan jadwal yang sudah dipakai.
- Pencarian jadwal aula berdasarkan tanggal.

## Anggota Kelompok 2

| Nama | NIM | Peran |
|---|---|---|
| Muhammad Zaki | 240111189 | Product Owner |
| Fitrianor Annisa | 240111078 | Scrum Master |
| Nur Syadiah | 240111217 | Developer (Antarmuka & Prototipe) |
| Puteri Firja | 240111225 | Developer (Penyimpanan Data & Logika Aplikasi) |
| Rohana Irliana | 240111262 | Developer (Pengujian & Dokumentasi) |

## Dokumen

Laporan, SRS, slide, dan wireframe ada di Google Drive kelompok
(folder "UTS RPL - Kelompok 2").
