# C. Field-Field Spesifik yang Dipakai di Project Capstone Ini

Berikut field wajib yang harus diisi untuk **setiap issue** di project capstone. Field ini dipakai dosen untuk memantau progres tim secara otomatis, jadi harus diisi dengan benar dan konsisten.

Analoginya seperti mengisi buku laporan kegiatan harian. Kalau satu kolom kosong atau ditulis asal, orang yang membaca laporan itu bisa salah paham soal apa yang sebenarnya sudah kalian kerjakan.

## 7. Sprint (tipe Iteration)

- **Tipe field**: Iteration.
- **Fungsi**: menandai issue tersebut dikerjakan pada Sprint atau iterasi ke berapa, misalnya "Sprint 1" atau "Sprint 2".
- **Kenapa penting**: dipakai untuk melihat beban kerja dan progres per periode waktu, bukan cuma progres keseluruhan. Ibaratnya membagi perjalanan jauh menjadi beberapa etape supaya kelihatan sudah sampai mana di tiap etape, bukan cuma tahu total jaraknya.

## 8. Story Point (SP)

- **Tipe field**: Number.
- **Fungsi**: mengukur **estimasi tingkat kesulitan atau usaha** pengerjaan sebuah issue, bukan durasi waktu secara harfiah. Semakin besar angkanya, semakin besar usaha yang dibutuhkan.
- **Analoginya**: seperti tingkat kepedasan di menu. Angka 1 berarti pekerjaan ringan, angka 8 berarti pekerjaan berat dan butuh banyak tenaga. Ini soal seberapa berat, bukan soal berapa jam.
- **Kenapa penting**: SP adalah dasar perhitungan **persentase progres** tim. Lihat halaman [[Aturan Penilaian|05-Aturan-Penilaian]] untuk detailnya.

## 9. Assignee

- **Tipe field**: Person (bawaan GitHub).
- **Fungsi**: menandai **siapa** yang bertanggung jawab mengerjakan issue tersebut.
- **Analoginya**: seperti menuliskan satu nama penanggung jawab di lembar piket. Kalau yang ditulis dua nama, saat ada yang tidak beres jadi saling lempar tanggung jawab.
- **Aturan capstone**: **wajib diisi satu orang saja** per issue. Lihat halaman [[Kesalahan Umum|06-Kesalahan-Umum]] poin 19 untuk alasannya.

## 10. Completed Date

- **Tipe field**: Date.
- **Fungsi**: mencatat **tanggal issue benar-benar selesai dikerjakan**.
- **Kenapa penting**: dipakai untuk menganalisis kecepatan kerja tim dan mendeteksi keterlambatan pengerjaan dibanding rencana Sprint. Mirip cap tanggal terima pada paket, dari situ ketahuan apakah barang datang tepat waktu atau telat.

## 11. Note

- **Tipe field**: Text.
- **Fungsi**: catatan tambahan bebas, misalnya kendala yang dihadapi, keputusan teknis, atau link referensi terkait issue tersebut.
- **Analoginya**: seperti memo tempel kuning di pinggir dokumen. Isinya tidak wajib, tapi sangat membantu orang lain memahami konteks.
- **Sifatnya**: opsional tapi sangat membantu, terutama kalau issue statusnya **Blocked**. Jelaskan penyebab blocked-nya di sini.

Sekarang kamu sudah tahu nama dan fungsi tiap field. Tinggal satu hal lagi yang belum dibahas: langkah konkretnya, mulai dari membuat project sampai mengisi field-field ini untuk satu issue. Bab berikutnya membahas praktiknya langkah demi langkah.

---
