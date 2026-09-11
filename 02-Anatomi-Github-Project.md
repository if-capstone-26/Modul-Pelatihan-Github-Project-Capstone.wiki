# B. GitHub Project

Di bab sebelumnya kamu sudah tahu GitHub Project itu papan tempel besar tempat semua Issue ditata. Sekarang saatnya membuka papan itu dan berkenalan dengan bagian-bagiannya.

## 4. Kolom atau Tampilan: Board, Table, dan Roadmap

GitHub Project menyediakan beberapa cara untuk melihat data yang sama. Kamu bisa berganti tampilan sesuai kebutuhan tanpa takut datanya berubah, karena sumbernya tetap satu, yaitu Issue yang sama.

Analoginya seperti melihat satu rombongan barang bawaan. Kamu bisa menatanya di rak (Board), mencatatnya di daftar tabel (Table), atau menyusunnya di garis waktu keberangkatan (Roadmap). Barangnya sama, hanya cara memandangnya yang berbeda.

| Tampilan | Cocok untuk | Ciri khas |
|---|---|---|
| **Board** | Melihat progres secara visual per tahap kerja | Berbentuk kolom (Todo, In Progress, Done, dan seterusnya). Tiap issue menjadi "kartu" yang bisa digeser (drag and drop) antar kolom |
| **Table** | Mengisi atau mengedit banyak field sekaligus, mirip spreadsheet | Berbentuk tabel dengan baris berisi issue dan kolom berisi field (Status, Assignee, SP, dan lainnya) |
| **Roadmap** | Melihat jadwal atau timeline pekerjaan | Berbentuk garis waktu (timeline), cocok untuk melihat kapan sebuah Sprint atau iterasi berlangsung |

> 💡 Untuk capstone, **Table view** paling praktis dipakai saat mengisi banyak field sekaligus (SP, Assignee, Sprint). Sementara **Board view** paling nyaman dipakai untuk update progres harian dengan cara menggeser status.

## 5. Konsep Status dan Cara Memindahkannya

**Status** adalah field bawaan di GitHub Project yang menunjukkan tahap pekerjaan sebuah issue. Bayangkan Status seperti stiker tempel di lembar tugas yang menandai posisi tugas itu sekarang: baru masuk, sedang dikerjakan, atau sudah beres. Nilai standarnya:

- **Todo**, artinya pekerjaan belum mulai dikerjakan.
- **In Progress**, artinya sedang dikerjakan.
- **Done**, artinya sudah selesai dikerjakan.
- **Blocked**, artinya pekerjaan terhenti karena ada kendala atau menunggu hal lain (jika kolom ini tersedia di project kalian).

### Cara memindahkan Status

**Cara 1, lewat Board view (drag and drop):**

1. Buka tab **Projects**, pilih project capstone, lalu pastikan tampilannya **Board**.
2. Cari kartu issue yang ingin diubah statusnya.
3. Klik dan tahan kartu tersebut, lalu seret ke kolom status yang sesuai, misalnya dari "Todo" ke "In Progress".
4. Lepaskan kartunya dan status akan berubah otomatis.

**Cara 2, lewat Table view (klik langsung):**

1. Buka tampilan **Table**.
2. Cari baris issue yang dimaksud.
3. Klik pada sel di kolom **Status**.
4. Pilih nilai status baru dari dropdown yang muncul.

Kedua cara ini sama-sama sah dan hasilnya identik, jadi pilih yang paling nyaman buat kamu.

## 6. Konsep Field Custom Secara Umum

Selain field bawaan (Title, Assignee, Status, Labels), GitHub Project memungkinkan pembuatan **field tambahan (custom field)** sesuai kebutuhan tim atau proyek.

Analoginya seperti formulir pendaftaran. Formulir standar cuma menanyakan nama dan alamat, tapi panitia bisa menambahkan kolom sendiri, misalnya "ukuran kaos" atau "alergi makanan", supaya data yang terkumpul sesuai kebutuhan acara. Beberapa tipe field yang tersedia:

- **Text**, untuk teks bebas, misalnya untuk Note.
- **Number**, untuk angka, misalnya untuk Story Point.
- **Date**, untuk tanggal, misalnya untuk Completed Date.
- **Single select**, untuk pilihan dari daftar tetap, misalnya Status berisi Todo, In Progress, atau Done.
- **Iteration**, untuk rentang waktu berulang, biasa dipakai untuk Sprint.

Field custom inilah yang membuat GitHub Project bisa disesuaikan dengan kebutuhan pemantauan capstone.

Sekarang kamu sudah paham konsep tampilan, Status, dan field custom secara umum. Pertanyaannya, field custom apa saja yang wajib ada di project capstone kalian, dan apa fungsi masing-masing? Itu yang dibahas satu per satu di bab berikutnya.

---
