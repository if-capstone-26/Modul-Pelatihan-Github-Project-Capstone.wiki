# D. Cara Kerja Praktis (Hands-on)

Bagian ini ibarat resep masakan. Ikuti langkahnya berurutan dari atas ke bawah, jangan meloncat, supaya hasilnya rapi dan datanya konsisten.

## 12. Cara Membuat GitHub Project (Ambil dari Template)

1. Buka repository capstone kalian di GitHub.
2. Klik tab **Projects** di bagian atas repository.
3. Klik tombol **New project**.
4. Pada pop-up yang muncul, pilih opsi **"Team planning"** atau template lain yang sesuai. Kalau dosen sudah menyediakan template khusus, pilih **"Import"** atau **"Use template"**, lalu masukkan link atau nama template tersebut.
5. Beri nama project, misalnya `Capstone - Tim A`.
6. Klik **Create**.
7. Setelah project terbuat, cek apakah field custom (Sprint, Story Point, Assignee, Completed Date, Note) sudah otomatis ada. Kalau template sudah menyediakan, field-field ini biasanya sudah langsung tersedia. **Jangan buat field baru dengan nama berbeda** (lihat poin 21).

## 13. Cara Mengisi Semua Field untuk 1 Issue Baru

1. Buat issue baru dengan cara buka tab **Issues**, klik **New issue**, isi judul dan deskripsi, lalu klik **Submit new issue**.
2. Tambahkan issue tersebut ke Project. Buka tab **Projects**, klik **+ Add item**, lalu cari dan pilih issue yang baru dibuat. Bisa juga langsung dari sidebar issue lewat bagian **Projects**, lalu pilih project capstone.
3. Buka tampilan **Table** di Project agar mudah mengisi banyak field sekaligus.
4. Isi setiap kolom pada baris issue tersebut:
   - **Status**, pilih `Todo` karena issue baru dibuat.
   - **Sprint**, pilih iterasi sprint yang sesuai, misalnya "Sprint 1".
   - **Story Point (SP)**, isi angka estimasi usaha, misalnya `3`.
   - **Assignee**, pilih **satu** nama anggota tim yang bertanggung jawab.
   - **Completed Date**, kosongkan dulu, baru diisi saat issue benar-benar selesai.
   - **Note**, isi jika ada catatan tambahan, boleh dikosongkan kalau belum perlu.
5. Pastikan semua field wajib (Status, Sprint, SP, Assignee) sudah terisi sebelum lanjut kerja.

## 14. Cara Memindahkan Status Seiring Progres Pekerjaan

Update status secara rutin mengikuti kemajuan kerja yang sebenarnya. Anggap ini seperti memindahkan pin di peta perjalanan supaya orang lain tahu posisi kalian sekarang.

1. Saat mulai mengerjakan, ubah **Status** dari `Todo` ke `In Progress` lewat drag and drop di Board, atau klik langsung di Table (lihat [[Anatomi GitHub Project|02-Anatomi-Github-Project]] poin 5).
2. Kalau pekerjaan terhenti karena kendala, misalnya menunggu API atau menunggu approval, ubah ke `Blocked` dan tuliskan alasannya di field **Note**.
3. Kalau kendala sudah selesai, ubah kembali ke `In Progress`.
4. Setelah pekerjaan benar-benar selesai dan sudah diverifikasi, ubah ke `Done`, lalu isi **Completed Date** dengan tanggal hari itu.

## 15. Cara Menutup (Close) Issue, dan Bedanya "Status = Done" dengan "Issue di-close"

Setelah pekerjaan **benar-benar selesai**, bukan sekadar dianggap selesai, tutup issue-nya:

1. Buka issue yang bersangkutan.
2. Scroll ke bawah, lalu klik tombol **Close issue**. Bisa juga tertutup otomatis lewat commit atau pull request yang menyebut `closes #nomor-issue`.

**Perbedaan penting:**

Anggap **Status = Done** itu seperti menggeser kartu tugas ke kotak "selesai" di papan tim, sedangkan **Issue di-close** itu seperti mengarsipkan berkas tugasnya secara resmi di lemari repository. Dua-duanya perlu dilakukan.

| | **Status = Done** | **Issue di-close** |
|---|---|---|
| Letaknya | Field di dalam GitHub Project | Status bawaan Issue (open atau closed) di level repository |
| Artinya | Menandai posisi progres di board atau table | Menandai issue sudah resmi ditutup dan tidak aktif lagi |
| Harus diisi manual? | Ya, kamu yang mengubah dari In Progress ke Done | Ya, kamu atau otomatisasi lewat PR yang meng-close |
| Konsekuensi kalau tidak sinkron | Progres terlihat "belum Done" padahal issue sudah closed, atau sebaliknya "Done" tapi issue masih open. Keduanya membuat data pemantauan tidak akurat | |

> ⚠️ **Kedua hal ini harus selalu selaras.** Kalau issue sudah di-close, pastikan Status-nya juga sudah `Done` dan Completed Date sudah terisi. Jangan sampai hanya salah satu yang diupdate.

Sampai sini kamu sudah bisa mengoperasikan project dari awal sampai issue ditutup. Mungkin ada yang bertanya, kenapa aturannya harus seketat ini, kenapa SP tidak boleh diisi belakangan, kenapa Status harus rajin digeser? Jawabannya ada di bab berikutnya, karena semua data ini nantinya jadi dasar penilaian.

---
