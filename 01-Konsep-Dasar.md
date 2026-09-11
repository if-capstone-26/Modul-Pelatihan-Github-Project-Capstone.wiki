# A. Konsep Dasar

Bagian ini menjelaskan tiga istilah paling dasar di GitHub yang wajib dipahami sebelum masuk ke GitHub Project.

## 1. Apa itu Repository?

**Repository** (sering disingkat **repo**) adalah tempat penyimpanan seluruh berkas proyek, mulai dari kode program, dokumentasi, gambar, sampai riwayat perubahan (history).

Bayangkan repository seperti sebuah lemari arsip proyek. Semua dokumen tim ada di dalam satu lemari itu, tertata rapi, dan setiap kali ada yang mengambil atau mengubah dokumen, ada catatan kecil yang mencatat siapa yang mengubah dan kapan. Isi lemari ini kira-kira:

- Semua source code dan file yang berhubungan dengan proyek.
- Catatan setiap perubahan (disebut commit): apa yang diubah, siapa yang mengubah, dan kapan.
- Ruang kerja bersama untuk banyak orang tanpa saling menimpa pekerjaan, lewat mekanisme seperti branch dan pull request.

Untuk capstone, satu tim biasanya punya **satu repository** yang menjadi pusat kerja: kode aplikasi, dokumentasi, dan juga **Issue** serta **Project** yang akan dibahas berikutnya.

Masalahnya, begitu proyek mulai berjalan, lemari arsip ini cepat penuh. Ada fitur yang harus dibuat, ada bug yang tiba-tiba muncul, ada ide yang belum sempat dikerjakan. Kalau semua itu cuma diingat di kepala atau dilempar di chat grup, pasti ada yang kelewat. Perlu ada cara untuk mencatat tiap pekerjaan itu satu per satu secara rapi. Di sinilah **Issue** masuk.

## 2. Apa itu Issue?

**Issue** adalah unit pencatatan pekerjaan, tugas, bug, atau ide di dalam sebuah repository.

Anggap saja Issue itu seperti satu lembar tiket tugas. Kalau di dapur restoran ada tiket "Meja 5 pesan nasi goreng", di proyek kalian ada tiket "Membuat halaman login". Satu tiket berisi satu pekerjaan yang jelas. Setiap Issue punya:

- **Judul**, yaitu ringkasan singkat pekerjaan, misalnya "Membuat halaman login".
- **Deskripsi**, yaitu penjelasan detail apa yang harus dikerjakan.
- **Label**, yaitu penanda kategori, misalnya `bug`, `feature`, atau `documentation`.
- **Assignee**, yaitu orang yang mengerjakan.
- **Komentar**, yaitu tempat diskusi terkait tugas tersebut.
- **Status open atau close**, yaitu penanda apakah pekerjaan masih berjalan atau sudah selesai.

Dalam konteks capstone, **setiap task atau pekerjaan individu di tim sebaiknya dibuatkan satu Issue**, karena Issue inilah yang nanti dihubungkan ke GitHub Project untuk dipantau progresnya.

Setelah tim membuat puluhan Issue, muncul masalah baru lagi. Daftarnya jadi panjang dan susah dilihat gambaran besarnya: mana yang sedang dikerjakan, siapa mengerjakan apa, dan berapa yang sudah selesai. Tim butuh satu tempat untuk menata dan memantau semua Issue itu sekaligus. Tempat itu adalah **GitHub Project**.

## 3. Apa itu GitHub Project (Board)?

**GitHub Project** adalah alat manajemen proyek yang menempel pada repository (atau organisasi), dipakai untuk mengorganisasi dan memantau kemajuan dari kumpulan Issue (dan Pull Request). Fungsinya mirip Trello atau Jira, tapi terintegrasi langsung dengan Issue di GitHub.

Kalau Issue adalah lembar tiket tugas, GitHub Project adalah papan tempel besar di dinding tempat semua tiket itu ditempel dan diatur. Dari satu papan itu, semua orang bisa langsung melihat tiket mana yang belum dikerjakan, sedang dikerjakan, dan sudah selesai.

Melalui GitHub Project, tim bisa:

- Melihat semua Issue dalam satu tampilan visual (Board, Table, atau Roadmap).
- Menambahkan **field custom** seperti Sprint, Story Point, dan Status.
- Memantau progres pekerjaan secara real-time. Data inilah yang nanti dipakai dosen untuk menilai perkembangan capstone tiap tim.

Sekarang kamu sudah kenal tiga istilah dasarnya: Repository, Issue, dan Project. Pertanyaan berikutnya, seperti apa wujud GitHub Project saat dibuka, dan bagian mana saja yang perlu kamu kenali? Itu yang dibahas di bab berikutnya.
