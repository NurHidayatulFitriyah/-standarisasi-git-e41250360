# Contributing Guide

## 1. Identitas Proyek

- Nama: Nur Hidayatul Fitriyah
- NIM: E41250360
- Mata Kuliah: Standarisasi Coding
- Pertemuan: 10 - Standarisasi Git
- Teknologi: JavaScript, Node.js, Git, dan GitHub

Dokumen ini bertujuan untuk menetapkan standar penggunaan
Git agar proses pengembangan perangkat lunak menjadi lebih
terstruktur, konsisten, dan mudah dipelihara.

## 2. Branch Convention

Format penamaan branch:

`<type>/<short-description>`

| Type | Kegunaan | Contoh |
|---|---|---|
| feature | Fitur baru | feature/123-user-login |
| fix | Perbaikan bug | fix/cart-total |
| hotfix | Perbaikan darurat | hotfix/payment-down |
| refactor | Perbaikan struktur kode | refactor/order-service |
| docs | Dokumentasi | docs/api-reference |
| test | Pengujian | test/checkout-flow |
| chore | Pemeliharaan | chore/update-deps |

### Aturan Penamaan Branch

- Menggunakan huruf kecil.
- Menggunakan tanda hubung (-) sebagai pemisah kata.
- Menyertakan nomor tiket apabila tersedia.
- Maksimal 50 karakter.
- Satu branch memiliki satu tujuan pekerjaan.

### Contoh Benar dan Salah

| Benar | Salah |
|---|---|
| feature/123-user-login | TambahFiturLogin |
| fix/cart-total | fix bug |
| docs/api-reference | newbranch |

## 3. Commit Convention

Format Conventional Commits:

`<type>(<scope>): <subject>`

| Type | Kegunaan |
|---|---|
| feat | Menambahkan fitur baru |
| fix | Memperbaiki bug |
| docs | Mengubah dokumentasi |
| style | Mengubah format kode |
| refactor | Memperbaiki struktur kode |
| perf | Meningkatkan performa |
| test | Menambah atau memperbaiki pengujian |
| build | Mengubah sistem build |
| ci | Mengubah konfigurasi CI/CD |
| chore | Pemeliharaan proyek |
| revert | Membatalkan commit sebelumnya |

### Aturan Commit

- Menggunakan kata kerja imperative, seperti add atau fix.
- Subject diawali huruf kecil.
- Tidak menggunakan titik pada akhir subject.
- Maksimal 50 karakter untuk subject.
- Maksimal 72 karakter per baris body.
- Memisahkan subject dan body dengan satu baris kosong.
- Satu commit memiliki satu tujuan perubahan.
- Menyertakan referensi issue apabila tersedia.

### Contoh Benar dan Salah

| Benar | Salah |
|---|---|
| feat(auth): add login feature | tambah fitur |
| fix(cart): correct total price | fix bug |
| docs(readme): update installation | update |
| refactor(user): simplify validation | wip |
| test(auth): add login test | test |

## 4. Pull Request

Pull Request digunakan untuk mengajukan perubahan sebelum
kode digabungkan ke branch utama.

### Aturan Pull Request

- Judul mengikuti format Conventional Commits.
- Satu Pull Request memiliki satu tujuan logis.
- Ukuran perubahan diusahakan kurang dari 400 baris.
- Mendapatkan minimal satu reviewer approval dalam kerja tim.
- Lolos pemeriksaan CI apabila tersedia.
- Tidak terdapat konflik dengan branch main.
- Menggunakan Squash Merge.

### Template Pull Request

#### Deskripsi
Jelaskan tujuan perubahan.

#### Perubahan
- Jelaskan fitur atau file yang mengalami perubahan.

#### Tipe Perubahan
- [ ] Bug fix
- [ ] Fitur baru
- [ ] Dokumentasi
- [ ] Breaking change

#### Checklist
- [ ] Kode telah diuji.
- [ ] Pengujian berhasil.
- [ ] Sudah melakukan self-review.
- [ ] Tidak terdapat konflik dengan main.
- [ ] Dokumentasi telah diperbarui jika diperlukan.

#### Referensi
Closes #123 (sesuaikan dengan nomor issue jika tersedia).

## 5. Code Review

Code review bertujuan untuk memastikan kualitas,
kebenaran logika, dan konsistensi kode program.

### Standar Komentar

| Label | Keterangan |
|---|---|
| blocking: | Wajib diperbaiki sebelum merge |
| nit: | Saran kecil yang bersifat opsional |
| question: | Memerlukan klarifikasi |
| praise: | Apresiasi terhadap kode yang baik |

### Tanggung Jawab Reviewer

- Memeriksa logika dan kebenaran kode.
- Memberikan komentar konstruktif dan spesifik.
- Membedakan komentar blocking dan non-blocking.
- Memberikan respons dalam 24 jam kerja.

### Tanggung Jawab Author

- Melakukan self-review sebelum mengajukan Pull Request.
- Menanggapi komentar reviewer.
- Memperbaiki perubahan yang bersifat blocking.
- Mendapatkan approval sebelum merge dalam kerja tim.

### Pengerjaan Individu

Pada pengerjaan individu, pemeriksaan kode dilakukan
melalui self-review dan pengujian sebelum merge.
Self-review tidak menggantikan approval reviewer independen.

## 6. Git Workflow

Proyek menggunakan pendekatan Trunk-Based Development
dengan branch main sebagai branch utama.

Tahapan pengembangan:

1. Berpindah ke branch main.
2. Mengambil perubahan terbaru menggunakan git pull.
3. Membuat feature branch dari main.
4. Mengerjakan perubahan sesuai tujuan.
5. Melakukan commit kecil dan atomik.
6. Melakukan push branch ke GitHub.
7. Membuat Pull Request.
8. Melakukan code review dan pemeriksaan CI.
9. Melakukan Squash Merge setelah pemeriksaan selesai.
10. Menghapus branch yang telah digabungkan.

Branch fitur diusahakan berumur kurang dari dua hari.
Branch main harus selalu berada dalam kondisi siap deploy.

## 7. Larangan

- Melakukan push langsung ke branch main.
- Menggunakan pesan commit yang tidak jelas.
- Melakukan commit file .env atau node_modules.
- Menyimpan password, token, atau credentials di repository.
- Melakukan merge tanpa pemeriksaan kode.
- Melakukan rebase pada branch yang digunakan bersama.

## 8. Kesimpulan

Penerapan standar Git membantu meningkatkan konsistensi
pengelolaan kode, mempermudah pelacakan perubahan, menjaga
kualitas perangkat lunak, dan mendukung kolaborasi dalam
proses pengembangan proyek.

## 9. Referensi

- Materi Standarisasi Coding Pertemuan 10.
- https://www.conventionalcommits.org/
- https://git-scm.com/book/en/v2
- https://commitlint.js.org/
