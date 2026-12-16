# Panduan Kontribusi

Dokumen ini berisi aturan penggunaan Git untuk proyek aplikasi web kami yang memakai Laravel (PHP) dan MySQL. Semua anggota tim wajib mengikuti aturan ini.

## Aturan Branch

Format: `<type>/<deskripsi-singkat>`

| Type | Kegunaan | Contoh |
|------|----------|--------|
| `feature/` | Fitur baru | `feature/123-user-login` |
| `fix/` | Perbaikan bug | `fix/cart-total` |
| `hotfix/` | Perbaikan darurat di production | `hotfix/payment-down` |
| `refactor/` | Merapikan kode | `refactor/order-service` |
| `docs/` | Dokumentasi | `docs/api-reference` |
| `test/` | Menambah test | `test/checkout-flow` |
| `chore/` | Pemeliharaan | `chore/update-deps` |

Aturan:
- Huruf kecil semua
- Pakai tanda hubung (-), tanpa spasi dan tanpa underscore
- Cantumkan nomor tiket jika ada
- Maksimal 50 karakter

Contoh benar: `feature/123-user-login`

Contoh salah: `Fitur_Login Baru`, `perbaikan`

## Aturan Commit Message

Format: `<type>(<scope>): <subject>`

Type yang dipakai: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.

Aturan:
- Subject memakai huruf kecil dan kata kerja dasar (add, bukan added)
- Subject maksimal 50 karakter dan tidak diakhiri titik
- Body dipisah satu baris kosong dari subject
- Referensi issue ditulis di akhir, misalnya `Closes #123`

Contoh benar:

```text
feat(auth): add JWT refresh token
fix(cart): correct total when discount applied
docs(readme): update installation steps
```

Contoh salah:

```text
update
fix bug
wip
asdf
```

## Pull Request

- Judul PR mengikuti format commit message
- Ukuran PR kurang dari 400 baris perubahan
- Minimal 1 reviewer harus menyetujui
- Pipeline CI harus lolos (jika ada)
- Gabungkan dengan Squash and merge
- Isi deskripsi PR: deskripsi, daftar perubahan, tipe perubahan, checklist, dan referensi issue

## Code Review

Label yang dipakai pada komentar:
- `blocking:` harus diperbaiki sebelum merge
- `nit:` saran kecil, boleh diabaikan
- `question:` butuh penjelasan
- `praise:` apresiasi untuk hasil yang bagus

## Alur Kerja

1. `git checkout main` lalu `git pull`
2. `git checkout -b feature/nama-fitur`
3. Kerjakan dan commit per perubahan kecil
4. `git push -u origin feature/nama-fitur`
5. Buat Pull Request di GitHub
6. Tunggu review dan CI
7. Squash and merge
8. Hapus branch

## Yang Dilarang

- Push langsung ke `main`
- Commit message yang tidak jelas seperti `wip`, `test`, atau `asdf`
- Commit file `.env`, `node_modules/`, `vendor/`, atau kredensial lain
- Rebase branch yang sudah di-push dan dipakai orang lain
