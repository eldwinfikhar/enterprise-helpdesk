# Evaluation Log

## [2026-11-29] Task 1: DDL Schema Batch 1 (IAM & Org)
- **Status:** `Resolved`
- **Iterasi 1 — Skor: 65/100**
  - **Kelemahan:**
    - Sintaks DDL gagal dieksekusi (*syntax errors*): penggunaan `CREATE_TABLE`, `DEFAULT=`, tanda kurung FK yang hilang di tabel pivot, kata kunci cadangan SQL (`group`), serta deklarasi kontradiktif `NULL NOT NULL`.
    - Cacat arsitektural fatal pada kolom `password VARCHAR(25)` yang memotong hash enkripsi Laravel (*Bcrypt* butuh 60 karakter, *Argon2* hingga 95+ karakter).
    - Hilangnya *Constraint* `UNIQUE` krusial pada `email`, `roles.name`, dan `permissions.slug`.
  - **Pelajaran:**
    - Selalu sediakan buffer panjang kolom yang aman untuk hash keamanan (standar enterprise: `VARCHAR(255)`).
    - Jaga integritas data autentikasi dan RBAC dengan `UNIQUE constraint`.
    - Gunakan penamaan semantik untuk menghindari bentrok dengan SQL Reserved Keywords.
- **Iterasi 2 — Skor: 90/100 (LULUS)**
  - **Perbaikan & Catatan:**
    - Seluruh kesalahan sintaks, tanda kurung foreign key, pemisah koma, dan *semicolon* telah diperbaiki dengan presisi.
    - Panjang password diperluas ke `VARCHAR(255)`, integritas `UNIQUE` pada `email`, `roles.name`, dan `permissions.slug` sudah terpasang.
    - Relasi *Self-Referencing* `departments.parent_id` sudah dilengkapi `ON DELETE SET NULL`.
    - *Catatan minor:* Kolom `group` pada tabel `permissions` masih merupakan kata kunci cadangan SQL (*Reserved Keyword* `GROUP BY`). Disarankan diubah menjadi `module` atau `permission_group`.

## [2026-12-06] Task 2: DDL Schema Batch 2 (Core Tickets, Comments, Attachments, Histories)
- **Status:** `Resolved`
- **Iterasi 1 — Skor: 60/100**
  - **Kelemahan:**
    - Cacat relasional fatal pada `ticket_comments`: tidak memiliki Foreign Key `ticket_id` (komentar terputus/yatim dari tiket) dan `user_id` (tidak diketahui siapa penulis komentar).
    - Desain kolom `tickets.number` bertipe `INT` tidak mendukung format kode tiket *enterprise* alfanumerik seperti `INC-202612-0001` (seharusnya `VARCHAR(30)`).
    - Celah desain pada `ticket_attachments`: hanya mengikat `ticket_comment_id NOT NULL` tanpa `ticket_id`, sehingga user tidak bisa melampirkan bukti gambar/log saat pertama kali membuat tiket tanpa komentar. Selain itu, nama constraint `fk_ta_ticket` merujuk ke `ticket_comments`.
    - *Catatan minor:* `payload JSON` pada `ticket_histories` belum mendeklarasikan nullability secara eksplisit (`NULL` / `NOT NULL`), serta belum ada *operational index* untuk query SLA (`status`, `resolution_due_at`).
  - **Pelajaran:**
    - Selalu verifikasi kembali daftar Foreign Key pada setiap tabel kolaborasi agar tidak ada entitas yang terisolasi (*orphan table*).
    - Rancang lampiran (*attachments*) agar fleksibel menempel pada entitas induk (`ticket_id NOT NULL`) maupun opsional pada balasan (`ticket_comment_id NULL`).
    - Gunakan tipe `VARCHAR` untuk kode referensi publik agar mendukung prefix dan *zero-padding*.
- **Iterasi 2 — Skor: 95/100 (LULUS)**
  - **Perbaikan & Catatan:**
    - `ticket_comments` sudah lengkap dengan `ticket_id` (`ON DELETE CASCADE`) dan `user_id` (`ON DELETE RESTRICT`), serta `visibility` default `'PUBLIC'`.
    - `ticket_attachments` sudah mendukung lampiran langsung di level tiket (`ticket_id NOT NULL`) sekaligus opsional di level komentar (`ticket_comment_id NULL`).
    - Penambahan `INDEX idx_tickets_status_resolution_due_at (status, resolution_due_at)` sudah tepat mengikuti kaidah *equality-first, range-second*.
    - `payload JSON NULL` sudah eksplisit.
    - *Catatan minor:* `ticket_number VARCHAR(12)` cukup ketat jika memakai format bertanggal penuh seperti `INC-202612-0001` (15 karakter); pertimbangkan memperlebarnya ke `VARCHAR(20)` atau `VARCHAR(30)` sebelum merge ke master schema.

