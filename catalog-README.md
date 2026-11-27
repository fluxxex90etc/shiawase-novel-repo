# Shiawase Novel Repo

Katalog IReader untuk ekstensi novel yang diperbaiki Yumi & Floppa
(fix selector yang sudah basi di repo upstream IReader).

Tambah di Shiawase: Settings → Content Sources → Extensions → Add repo,
type **IReader**, URL:

```
https://raw.githubusercontent.com/fluxxex90etc/shiawase-novel-repo/repo/index.min.json
```

Isi (branch `repo`):
- `index.json` / `index.min.json` — daftar ekstensi (format sama seperti
  IReader repov2: array berisi pkg, apk, name, id, lang, code, version,
  description, nsfw, sourceDir)
- `apk/` — file APK ekstensi
- `icon/` — ikon ekstensi
