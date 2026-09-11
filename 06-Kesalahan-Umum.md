# F. Kesalahan Umum yang Perlu Diantisipasi

Berikut kesalahan yang paling sering terjadi saat tim mengelola GitHub Project. Hindari hal-hal ini supaya data pemantauan dan penilaian tetap akurat.

Anggap bagian ini seperti rambu "hati-hati jalan berlubang". Orang lain sudah pernah terperosok di titik yang sama, jadi kamu tinggal menghindarinya.

## 19. Assign Lebih dari 1 Orang ke 1 Issue

**Masalah**: meng-assign dua orang atau lebih ke satu issue yang sama membuat sistem pemantauan tidak bisa menentukan **siapa sebenarnya yang mengerjakan** dan berapa kontribusi masing-masing.

**Analoginya**: seperti satu kursi bioskop yang dipesan dua nama. Saat filmnya penuh dan terjadi masalah, tidak jelas kursi itu hak siapa.

**Akibat**:

- Data beban kerja per mahasiswa jadi tidak akurat. SP bisa terhitung dobel untuk dua orang, padahal usahanya cuma untuk satu issue.
- Akuntabilitas jadi kabur. Kalau issue tidak selesai, tidak jelas siapa yang bertanggung jawab.

**Solusi**: assign **hanya satu orang** per issue. Kalau pekerjaan memang butuh kolaborasi dua orang, pecah menjadi dua issue terpisah dengan SP masing-masing.

## 20. Lupa Memindahkan Status Setelah Selesai Kerja

**Masalah**: tugas di kode atau aplikasi sudah selesai, tapi lupa mengubah Status di GitHub Project dari `In Progress` ke `Done`.

**Analoginya**: seperti sudah sampai rumah tapi lupa mematikan share lokasi. Orang yang memantau masih melihat kamu di jalan, padahal sudah sampai.

**Akibat**:

- Progres terlihat seolah masih berjalan, padahal sudah selesai.
- SP dari pekerjaan yang sudah selesai tidak ikut terhitung ke progres keseluruhan (lihat [[Aturan Penilaian|05-Aturan-Penilaian]] poin 18).
- Completed Date jadi ikut tidak terisi.

**Solusi**: jadikan kebiasaan. Setiap kali selesai mengerjakan sesuatu, langsung update Status dan Completed Date saat itu juga, jangan ditunda sampai akhir minggu.

## 21. Menulis Nama Field Baru Sendiri yang Beda dari Template

**Masalah**: membuat field baru dengan nama yang mirip tapi tidak sama persis dengan template resmi. Misalnya mengetik `sprint` dengan huruf kecil semua padahal field resminya bernama `Sprint`, atau membuat field `Story Points` padahal nama resminya `Story Point (SP)`.

**Analoginya**: seperti menaruh surat di kotak pos milik tetangga yang alamatnya cuma beda satu huruf. Suratnya benar-benar kamu tulis, tapi tidak akan pernah sampai ke tujuan.

**Akibat**:

- Sistem otomatis yang menarik data dari Project, misalnya untuk direkap ke sheet penilaian, tidak akan mengenali field baru tersebut, karena ia mencari nama field yang persis sesuai template.
- Data yang kamu isi di field buatan sendiri ini tidak akan terhitung sama sekali dalam pemantauan, walaupun sudah diisi dengan benar.

**Solusi**:

- **Jangan pernah membuat field baru sendiri** untuk hal yang sudah disediakan template (Sprint, Story Point, Assignee, Status, Completed Date, Note).
- Selalu gunakan field yang sudah ada di project, yaitu hasil import dari template resmi.
- Kalau ragu apakah field sudah benar, bandingkan nama dan tipe field dengan daftar di halaman [[Field Capstone|03-Field-Capstone]].

---

Sampai di sini kamu sudah paham konsep dasar, cara pakai, aturan penilaian, dan kesalahan yang harus dihindari. Langkah berikutnya sederhana: buka GitHub Project tim kamu sekarang, cek satu per satu apakah semua issue sudah punya Sprint, SP, Assignee, dan Status yang benar. Kalau semua sudah rapi, pemantauan dosen akan berjalan mulus dan penilaian tim kamu berangkat dari data yang jujur.
