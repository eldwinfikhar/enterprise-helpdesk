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

