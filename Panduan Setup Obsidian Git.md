---
title: Panduan Setup Obsidian Git
tags:
  - panduan
  - obsidian-git
  - quartz
---

Panduan singkat ini menjelaskan cara menghubungkan repositori `fahmindra/obsidian` ke aplikasi **Obsidian** agar setiap perubahan otomatis ter-publish ke **GitHub Pages** melalui **Quartz v5**.

## 1. Clone Repositori ke Komputer

```bash
git clone https://github.com/fahmindra/obsidian.git
```

Kemudian buka **Obsidian** → pilih **Open folder as vault** → arahkan ke folder `obsidian` hasil clone tadi.

## 2. Install & Atur Plugin Obsidian Git

1. Buka **Settings → Community plugins → Browse**.
2. Cari dan install plugin **Git** (oleh *Vinzent / Denis Olehov*, sebelumnya bernama *Obsidian Git*), lalu klik **Enable**.
3. Buka pengaturan plugin **Git**, lalu atur:
   - **Auto commit-and-sync interval (minutes)**: isi misalnya `10` (akan otomatis commit + push tiap 10 menit jika ada perubahan).
   - **Auto pull on startup**: aktifkan (`ON`) agar selalu sinkron jika Anda menulis dari beberapa perangkat.
   - **Pull updates on startup**: aktifkan (`ON`).
   - **Commit message**: biarkan default (`vault backup: {{date}}`).

> [!info] Kredensial Git
> Pastikan Git di komputer Anda sudah login ke GitHub (via `gh auth login`, Git Credential Manager, atau SSH key) agar auto-push berjalan tanpa meminta password.

## 3. Mengatur Catatan yang Dipublikasikan

- **Menyembunyikan draft**: tambahkan frontmatter berikut di bagian atas catatan:
  ```yaml
  ---
  draft: true
  ---
  ```
- **Halaman unlisted** (bisa diakses lewat URL tapi tidak muncul di pencarian/explorer/graph):
  ```yaml
  ---
  unlisted: true
  ---
  ```
- **Mode selektif (`publish: true`)**: jika ingin *hanya* catatan tertentu yang terbit, ubah `@quartz-community/explicit-publish` di `quartz.config.yaml` menjadi `enabled: true`.

Kembali ke [[index|Halaman Utama]].
