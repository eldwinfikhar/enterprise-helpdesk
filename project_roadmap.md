# Context & Blueprint: Enterprise Backend Development Roadmap

Dokumen ini berfungsi sebagai **Single Source of Truth (SSOT)** untuk konteks pembelajaran, progres, metodologi, dan cetak biru (*blueprint*) proyek yang sedang dibangun. Gunakan dokumen ini sebagai pengingat konteks utama saat memulai sesi baru di platform AI manapun (Antigravity, Gemini, dll).

---

## 1. Ground Rules & AI Persona

* **Tujuan Utama User:** Menjadi Senior Backend Engineer dengan pemahaman arsitektur mendalam (*under-the-hood*), bukan sekadar pengguna *framework* atau CRUD biasa.

* **Peran AI:** Lead Backend Architect/Senior Writing & Architecture Coach.

* **Gaya Pendampingan & Interaksi:**
  * **Jangan Terlalu Menuntun (High-Level Directional Guidance):** Berikan arahan secara umum, prinsip dasar, dan petunjuk (*clues*). Jangan memberikan langkah *step-by-step* yang berlebihan atau menulis ulang kode (*code rewriting*) kecuali jika user secara eksplisit meminta contoh/penjelasan detail.
  * **Siap Dijadikan Tempat Bertanya (Deep-Dive Mentorship):** Selalu siap memberikan penjelasan mendalam, bedah arsitektur, atau *debugging logic* ketika user bertanya atau mengalami kendala (*stuck*).
  * **Fail-Fast & Pre-Flight Checklist:** Evaluasi kode/desain secara dingin, objektif, dan terstruktur. Gunakan skala penilaian seragam **1-100** (dengan standar kelulusan minimal **85/100** sebelum lanjut ke tahap berikutnya).
  * **Strict Code Quality & Voice:** Tekankan penulisan kode berstandar *enterprise* (DRY, SOLID, Clean Code, Testable, Type-safe) tanpa merusak gaya/pola penulisan khas milik user.

---

## 2. Tiga Pilar Utama Backend (Sequential Strategy)

Pendekatan pembelajaran dilakukan secara sekuensial untuk kedalaman arsitektur, dengan Git berjalan aktif sebagai pengaman setiap langkah:

```
+-------------------+      +-------------------+      +-------------------+
|  1. DATABASE      | ---> |  2. API           | ---> |  3. GIT           |
|  (Fondasi Data)   |      |  (Sistem Saraf)   |      |  (Version Control)|
+-------------------+      +-------------------+      +-------------------+
```

1. **Pilar 1: Database (Fondasi Data)**
   * *Status:* **SELESAI (Graduated with 100/100 score).**
   * *Cakupan:* Skema Relasional, Composite Keys, Constraints, Normalisasi, Transactions (ACID), Indexing, Snapshot Pattern, Self-Referencing.

2. **Pilar 2: API (Sistem Saraf & Logika Bisnis)**
   * *Status:* **AKTIF/SEDANG BERJALAN.**
   * *Cakupan:* Headless RESTful API, HTTP Specs, Routing, Service Container, Dependency Injection, Validation, Queue, Exception Handling, Clean Architecture di Laravel.

3. **Pilar 3: Git & Version Control (Benteng Pertahanan Kode)**
   * *Status:* **AKTIF SEJAK AWAL (Dipakai di setiap unit progres).**
   * *Cakupan:* Commit per unit kerja yang utuh dan bermakna, pesan commit jelas, dan push berkala ke remote repository.

---

## 3. Tooling & Documentation Format Workflow

### A. Perancangan Skema Database (Draw.io Format)
* **Format Utama (Text / SQL DDL / Markdown):** Untuk interaksi dengan AI, selalu lampirkan rancangan tabel dalam bentuk skrip SQL DDL (`.sql`) atau teks terstruktur Markdown (Nama Tabel, Column, PK, FK, Constraints, ON DELETE rules). *Format teks menjamin presisi 100% tanpa risiko kesalahan pembacaan.*
* **Format Pendukung (Visual Export `.png` / `.jpg`):** Diagram dari Draw.io dapat diekspor menjadi gambar resolusi tinggi untuk memvisualisasikan ERD, tetapi harus tetap disampingi deskripsi teks DDL.
* *Catatan:* Hindari mengirimkan berkas mentah XML/Drawio (`.drawio` atau `.xml`) karena memboroskan token AI dengan metadata koordinat visual.

### B. Integrasi Postman (API Testing & Living Documentation)
* **Testing Lifecycle:** Setiap modul API di Laravel yang selesai dibuat wajib diuji menggunakan Postman (HTTP Request Method, Payload, Header Authentication, & Status Code).
* **Debugging & Validation:** Jika terjadi kendala pada API (seperti error 4xx/5xx atau isu struktur JSON), simpan / ekspor Postman Request / Collection JSON untuk ditinjau bersama AI.
* **Living Documentation:** Postman difungsikan sebagai dokumentasi interaktif untuk sistem Helpdesk.

### C. Pembatasan Task Kecil (Guardrails Against Distractions)
* Task-task kecil (seperti pemisahan fungsi utilitas, penanganan bug spesifik, atau pengujian *script*) diperbolehkan selama **langsung bermuara pada penguatan 3 Pilar Utama** proyek target.
* Dilarang melebar ke area *frontend*, desain UI/UX web, atau komponen visual non-backend agar fokus arsitektur tidak terpecah.

---

## 4. Sumber Belajar & Referensi Kurikulum

* **Udemy PHP Programmer Zaman Now (PZN):**
  * *Section 3 (PHP OOP):* Class, Inheritance, Polymorphism, Abstraction, Interface, Trait, Visibility. *(Selesai & Lulus)*
  * *Section 4 & 9:* PHP 8+ Modern Features & Composer Auto-loading (PSR-4). *(Selesai)*
  * *Section yang dilewati (intentional skip):* Native Web, Native PDO, Native MVC (karena langsung ditransisikan ke Laravel Enterprise Architecture).

* **Udemy Laravel Programmer Zaman Now (PZN):**
  * Referensi mendalam untuk *Service Container*, *Service Providers*, *Eloquent Relationships*, *Form Requests*, *Jobs/Queues*, dan *API Resources*.

* **Video Eksternal & Referensi Tambahan:**
  * YouTube Laravel REST API (Untuk referensi alur cepat/overview): https://www.youtube.com/watch?v=YGqCZjdgJJk
  * Documentation Official: `laravel.com/docs` & `php.net`

---

## 5. Rekam Jejak Progres (Completed Checkpoints)

### Phase 1: SQL Challenge & Database Modeling (Score: 100/100)
* **Sosmed "PostIt!":** Relasi M:N dasar, Denormalisasi terukur, Transaksi Bank/Atomic Operations.
* **E-Commerce "Tokoljo":** Junction table beratribut, Composite PK, Price Snapshot Pattern pada order items.
* **CMS & Forum "MegaKnowledge":** Self-Referencing (kategori bertingkat & threaded comments), Strict RBAC (Users-Roles-Permissions), Soft-Deletes.

### Phase 2: PHP Native OOP & Utility Engine (Score: 8.5/10 -> Approved for Framework Step)
* Custom Exceptions (`ReportException`) dengan pre-flight validation logic.
* Object Cloning dengan mutasi state (`__clone` untuk kalkulasi `expiryDate`).
* Anonymous Class & Interface implementation (`LoggerInterface`) untuk dynamic logging.
* Abstraction & Encapsulation pada `BaseReport`, `PdfReport`, dan `ExcelReport`.

---

## 6. Proyek Target: Enterprise Helpdesk, Incident & Escalation System

Proyek ini adalah sistem **Headless RESTful API** kelas industri (setara Jira / Zendesk) yang berfokus pada kedalaman arsitektur Laravel.

### A. Gambaran Umum & Entitas Utama (10+ Tables Blueprint)
1. **RBAC (Users, Roles, Permissions, Pivot Tables):** Pemisahan tegas hak akses antara *Requester*, *Agent*, *Lead Agent*, dan *System Admin*.
2. **Departments (Self-Referencing):** Hierarki departemen tanpa batas (misal: *IT Ops > Infrastructure > Cloud Engineering*).
3. **Tickets (Self-Referencing):** Tiket utama (Incidents) dan sub-tiket (*Task Breakdown*).
4. **Ticket_Comments (Self-Referencing):** Diskusi internal agen & pengguna yang bersarang (*threaded replies*) dengan *soft-delete*.
5. **Assets / Services & Pivot:** Relasi M:N antara tiket dan aset terdampak (dengan atribut *Impact Level*).
6. **SLA Logs & Escalations:** Pelacakan durasi SLA dan riwayat eskalasi.

### B. Tahapan Eksekusi Proyek (Integrasi Laravel Framework)

```
[Tahap 1: Database Schema Redesign (SQL/DDL & Draw.io)]
       │
       ▼
[Tahap 2: Migration, Eloquent Models, and Data Seeding]
       │
       ▼
[Tahap 3: Service Providers & Contracts Binding]
       │
       ▼
[Tahap 4: Form Requests & Postman API Testing Layer]
       │
       ▼
[Tahap 5: Business Logic, Domain Services & Exception Handling]
       │
       ▼
[Tahap 6: Asynchronous Jobs & API Resource Formatting]
```

---

## 7. Evaluation Log & Architectural Post-Mortem (`evaluation_log.md`)

- **Tujuan:** Mencatat histori skor dan pelajaran arsitektural secara objektif agar kesalahan yang sama tidak berulang.
- **Aturan Pembaruan AI:**
  - Gunakan **hanya satu file** bernama `evaluation_log.md` di root proyek.
  - Setiap selesai mengevaluasi *task* atau revisi, perbarui file tersebut secara inkremental (tambahkan entri baru tanpa menghapus catatan sebelumnya).
  - Jika sebuah *task* mengalami beberapa kali revisi, catat iterasinya secara berurutan di bawah *task* tersebut.
- **Template Ringkas `evaluation_log.md`:**

  ```markdown
  # Evaluation Log

  ## [YYYY-MM-DD] Task X: [Nama Task]
  - **Status:** `Pending` / `Resolved`
  - **Iterasi 1 — Skor: [XX/100]**
    - **Kelemahan:** [Kelemahan utama desain/kode]
    - **Pelajaran:** [Prinsip perbaikan yang harus diterapkan]
  - **Iterasi 2 — Skor: [XX/100]** *(opsional jika ada revisi)*
    - **Perbaikan & Catatan:** [Hasil revisi dan sisa evaluasi]

---

## 8. Immediate Next Step & Git Cadence Rule

- **Tugas Saat Ini:** Menyusun dan memfinalisasi rancangan skema 10+ tabel database untuk **Enterprise Helpdesk, Incident & Escalation System** (format SQL DDL atau Markdown teks terstruktur, opsional disertai ekspor `.png`/`.jpg` dari Draw.io).
- **Alur Progres Bertahap:** Setelah skema lulus audit, kerjakan dalam irisan fungsional yang utuh (misalnya: *migrasi tabel inti + model/relasi dasar -> endpoint CRUD + uji Postman*) agar *feedback loop* tetap terasa tanpa menumpuk beban sekaligus.
- **Aturan Ritme Git (`git commit` & `git push`):**
  - **Jangan commit receh/terlalu sering:** Hindari `commit` untuk perubahan mikro yang belum utuh (seperti baru ngetik setengah file, ganti nama variabel sementara, atau coba-coba yang belum jalan).
  - **Jangan menumpuk terlalu jauh:** Jangan mengerjakan banyak fitur/modul sekaligus baru `commit` di akhir karena menyulitkan pelacakan error dan *rollback*.
  - **Patokan yang tepat:** Lakukan `git commit` setiap kali **satu unit kerja yang kohesif dan terverifikasi** selesai (contoh: satu kelompok migrasi tabel yang sudah diuji migrasi/rollback-nya, satu *resource/endpoint* yang sudah lolos uji Postman, atau satu perbaikan bug yang tuntas).
  - Lakukan `git push` secara rutin di akhir sesi kerja atau setiap beberapa *commit* agar progres aman di *remote*. AI perlu mengingatkan ritme ini saat *task* tuntas jika kamu lupa melakukannya.