# E. Aturan Main Khusus Capstone

Bagian ini menjelaskan alasan di balik aturan pengisian field. Tujuannya satu, yaitu supaya data di GitHub Project bisa dipakai sebagai bahan penilaian yang adil untuk semua tim.

Analoginya seperti lomba lari yang wasitnya menilai dari data di papan skor, bukan dari cerita peserta. Kalau kalian tidak menempelkan waktu di papan skor, wasit menganggap kalian belum sampai garis itu, walaupun sebenarnya sudah. Jadi mengisi field dengan benar bukan sekadar formalitas, tapi cara kalian melapor bahwa pekerjaan itu ada dan sudah berjalan.

## 16. Kenapa SP Harus Ditentukan di Awal, Bukan Setelah Selesai

Story Point (SP) harus diisi saat issue baru dibuat dan direncanakan, bukan ditambahkan belakangan setelah pekerjaannya kelar.

Persentase progres tim dihitung dari perbandingan SP yang sudah `Done` terhadap total SP yang direncanakan. Kalau SP baru diisi setelah pekerjaan selesai, angka "total rencana" jadi ikut bergerak terus, sehingga persentase progres tidak pernah menggambarkan keadaan yang sebenarnya.

Analoginya seperti mengisi kuota belanja bulanan. Kamu menetapkan target belanja di awal bulan, lalu mencoret item yang sudah dibeli. Kalau target belanjanya baru kamu tulis setiap kali selesai membeli sesuatu, kamu tidak akan pernah tahu sudah sejauh mana belanja bulan ini dibanding rencananya, karena rencananya menyesuaikan terus dengan yang sudah dibeli.

Aturannya:

- Tentukan SP setiap issue saat perencanaan Sprint, sebelum pengerjaan dimulai.
- Jangan mengubah SP di tengah jalan hanya karena ternyata pekerjaannya lebih mudah atau lebih sulit. Kalau memang perlu dipecah, buat issue baru.

## 17. Kenapa Status Harus Rutin di-Update

Status setiap issue harus dipindahkan mengikuti kemajuan kerja yang sebenarnya, idealnya di hari yang sama saat pekerjaan mulai atau selesai.

Dosen tidak menonton kalian bekerja setiap hari. Yang dipantau otomatis oleh dosen adalah Status di GitHub Project. Kalau Status tidak pernah digeser, dari sisi dosen tim kalian terlihat diam saja, walaupun di belakang layar kerjanya jalan terus.

Analoginya seperti kurir paket yang harus scan barang di tiap titik. Kalau kurirnya bekerja tapi tidak pernah scan, di aplikasi pelanggan statusnya tetap "paket belum bergerak". Yang dinilai adalah jejak scan-nya, bukan usaha kurir yang tidak tercatat.

Aturannya:

- Geser Status ke `In Progress` begitu mulai mengerjakan.
- Geser ke `Done` dan isi Completed Date begitu pekerjaan selesai dan diverifikasi.
- Pakai `Blocked` kalau berhenti karena kendala, dan tulis sebabnya di Note.
- Jangan menumpuk update Status sampai akhir minggu atau mendekati deadline.

## 18. Konsekuensi kalau Field Tidak Diisi atau Salah Isi

Sistem penilaian membaca field apa adanya. Sistem tidak bisa menebak maksud kalian, jadi field yang kosong atau salah dianggap sesuai isinya yang terlihat, bukan sesuai niat kalian.

Beberapa contoh akibatnya:

- **SP kosong** dianggap `0`. Artinya pekerjaan itu tidak menambah progres tim sama sekali walaupun sudah `Done`.
- **Status tidak digeser ke `Done`** membuat SP pekerjaan tersebut tidak ikut dihitung sebagai progres, seolah belum dikerjakan.
- **Assignee kosong atau diisi lebih dari satu orang** membuat kontribusi tidak bisa dihitung per mahasiswa dengan adil.
- **Completed Date kosong** padahal Status sudah `Done` membuat analisis kecepatan dan keterlambatan tim jadi tidak akurat.
- **Nama field dibuat sendiri di luar template** membuat isinya tidak terbaca sama sekali oleh sistem rekap (lihat [[Kesalahan Umum|06-Kesalahan-Umum]] poin 21).

Analoginya seperti mengisi lembar jawaban ujian di kolom yang salah. Jawaban kalian bisa jadi benar, tapi karena diletakkan bukan di tempat yang dibaca pemeriksa, nilainya tetap nol. Maka biasakan mengecek ulang setiap field sebelum menganggap sebuah issue beres.

Sekarang kamu sudah tahu alasan di balik setiap aturan. Supaya lebih konkret, bab terakhir mengumpulkan kesalahan-kesalahan yang paling sering bikin tim lain kena akibat seperti di atas, supaya kamu bisa menghindarinya sejak awal.

---
