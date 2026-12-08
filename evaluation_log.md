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

## [2026-12-08] Task 3: DDL Schema Batch 3 (Assets, SLA & Escalations)
- **Status:** `Resolved`
- **Iterasi 1 — Skor: 75/100**
  - **Kelemahan:**
    - *Syntax error* pada `ticket_escalations` (`ticket_id INT UNSIGNED NOT NULL ON DELETE CASCADE`): klausa `ON DELETE CASCADE` ditulis di definisi kolom padahal sudah ada di blok `CONSTRAINT fk_te_ticket`, menyebabkan skrip gagal dieksekusi.
    - Celah integritas data pada `ticket_assets`: memakai surrogate `id` tanpa *Composite `UNIQUE` constraint* pada `(ticket_id, asset_id)` (atau Composite PK), sehingga aset yang sama bisa diikat berkali-kali ke satu tiket dengan `impact_level` yang saling bertentangan.
    - Ketidakketatan tipe & nullability pada `sla_policies`: `response_time_minutes` dan `resolution_time_minutes` belum `UNSIGNED` (membuka peluang nilai negatif), dan `is_active` belum eksplisit `NOT NULL`.
    - *Catatan minor:* `assets.asset_code VARCHAR(15)` agak sempit untuk kode layanan/cloud, `assets.category` sebaiknya `NOT NULL`, serta pertimbangkan strategi pencegahan duplikasi rule aktif `(department_id, priority)` di `sla_policies`.
  - **Pelajaran:**
    - Junction table yang memakai surrogate `id` **wajib** memiliki `UNIQUE (fk_a, fk_b)` untuk mencegah duplikasi relasi.
    - Selalu verifikasi bahwa klausa `ON DELETE` hanya diletakkan pada deklarasi `FOREIGN KEY`, bukan di deklarasi tipe kolom.
    - Gunakan `UNSIGNED` untuk semua kolom durasi/kuantitas yang mustahil bernilai negatif.
- **Iterasi 2 — Skor: 82/100**
  - **Perbaikan & Catatan:**
    - Desain arsitektur sudah solid: `ticket_assets` beralih ke Composite PK `(ticket_id, asset_id)`, `assets.category` sudah `NOT NULL` dengan fallback `'OTHER'`, `ticket_escalations` sudah bersih dari error kolom, dan `sla_policies` sudah memiliki index `(department_id, priority, is_active)`.
    - **Penahan kelulusan (1 blocker):** Terdapat *typo* sintaks di `sla_policies.response_time_minutes` (`IN UNSIGNEDT` alih-alih `INT UNSIGNED`), menyebabkan skrip belum dapat dieksekusi.
    - *Catatan kerapian:* Sebaiknya kelompokkan deklarasi `INDEX` di bawah seluruh definisi kolom (sejajar dengan `CONSTRAINT`), serta pertimbangkan memperlebar `assets.asset_code` dari `VARCHAR(15)` ke `VARCHAR(30)` sebelum merge ke master schema.
- **Iterasi 3 — Skor: 84/100**
  - **Perbaikan & Catatan:**
    - Posisi `INDEX` pada `sla_policies` sudah rapi di bawah kolom, dan `assets.asset_code` diperlebar menjadi `VARCHAR(30)` (selain itu `batch1.sql` & `batch2.sql` juga sudah merapikan `permission_group` dan `ticket_number VARCHAR(20)`).
    - **Sisa 1 typo blocker:** Pada `sla_policies` baris 32 masih tertulis `IN UNSIGNED` (kurang huruf `T` pada `INT`), sehingga belum lulus pre-flight eksekusi SQL.
- **Iterasi 4 — Skor: 96/100 (LULUS)**
  - **Perbaikan & Catatan:**
    - Typo `IN UNSIGNED` pada `sla_policies.response_time_minutes` telah diperbaiki menjadi `INT UNSIGNED`. Seluruh sintaks, constraint, dan index Batch 3 valid.

## [2026-12-08] Milestone Tahap 1: Final Master Schema (`helpdesk_master_scheme.sql`) & Rekap Task 1–3
- **Status:** `Resolved`
- **Skor Kualitas Master Schema (`helpdesk_master_scheme.sql`) — 96/100 (LULUS)**
  - **Keunggulan:**
    - Seluruh 14 tabel tergabung dengan urutan dependensi topologi yang presisi (`sla_policies` dibuat sebelum `tickets`).
    - Seluruh nama constraint FK dan index unik tanpa tabrakan, tipe PK–FK konsisten (`INT UNSIGNED`), serta aturan `ON DELETE` (`CASCADE` / `SET NULL` / `RESTRICT`) selaras dengan nullability.
    - *Catatan minor untuk Laravel Migration:* `users.email VARCHAR(50)` dan `users.phone_number VARCHAR(14)` disarankan diperlebar (misal `VARCHAR(255)` dan `VARCHAR(20)`) saat ditulis ke migration Laravel.
- **Skor Rekap Keseluruhan Task 1–3 (Berbobot Proses & Hasil Akhir) — 87/100 (LULUS)**
  - **Pelajaran Utama Fase Desain DDL:**
    - Tren perbaikan sangat kuat (Task 1: 65→90+, Task 2: 60→95+, Task 3: 75→96), namun *first-pass rigor* (pengecekan sintaks dasar, kelengkapan FK relasional, dan keunikan junction table sebelum submit) masih menjadi titik lemah yang menurunkan skor kumulatif. Biasakan melakukan *self-checklist* menyeluruh sebelum mengajukan review.

