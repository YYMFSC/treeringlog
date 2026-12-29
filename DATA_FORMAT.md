# TreeRingLog Open Data Format Specification (v1)

This document specifies the on-disk, Git-synced, and cold-backup formats produced by **TreeRingLog** (`io.github.yymfsc.treeringlog`).

Any tool, script, or future AI can read, edit, or migrate a TreeRingLog archive without the Android app.

---

## 1. Repository Layout

TreeRingLog stores text records in a self-contained directory (named `family-memory-repo/` locally, and synced to a user-chosen GitHub private repository when enabled):

```text
family-memory-repo/
├── family_tree.yaml
└── people/
    └── <person_id>/
        ├── profile.md
        ├── media_index.json
        └── logs/
            └── YYYY-MM.md
```

- All text files are UTF-8 encoded with LF line endings.
- `<person_id>` is lowercased ASCII containing only `[a-z0-9_-]`.

---

## 2. `family_tree.yaml`

A YAML list of people tracked in the archive:

```yaml
- id: me
  name: Dad
  relation: Self
  createdAt: 2026-12-29
- id: son
  name: Leo
  relation: Son
  createdAt: 2026-12-29
```

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | string | Unique folder name under `people/`. |
| `name` | string | Display name. |
| `relation` | string | Short label describing relationship. |
| `createdAt` | string | ISO-8601 date (`YYYY-MM-DD`). |

---

## 3. `people/<person_id>/profile.md`

A long-lived Markdown summary for a person, with YAML frontmatter:

```markdown
---
id: me
name: Dad
relation: Self
created_at: 2026-12-29
---

# Dad (Self)

## Profile
- Character notes, values, habits, and background context.
```

This file is included as context when optional AI chat or distillation is used.

---

## 4. `people/<person_id>/logs/YYYY-MM.md`

Entries are grouped into one Markdown file per person per calendar month (`YYYY-MM`).

Each entry starts with a level-2 heading containing the date, optional time, and title, followed by body text and optional `#tags`:

```markdown
## 2026-12-29 21:15 A small thought for the future

Went for a walk after dinner and realized how many small decisions end up becoming turning points years later.

#reflection #daily
```

- Headings (`## YYYY-MM-DD ...`) are used by the calendar, timeline, and search views.
- Inline `#tags` (Unicode letters, digits, `_`, `-`) are indexed per person.

---

## 5. `people/<person_id>/media_index.json`

TreeRingLog uses a **zero-copy** media strategy: original photos, videos, and audio stay in the device's system gallery rather than being duplicated inside the Git repository.

`media_index.json` is a JSON array of media descriptor objects:

```json
[
  {
    "id": "m_1735478100",
    "date": "2026-12-29",
    "originalName": "IMG_20261229_211500.jpg",
    "sizeBytes": 3145728,
    "sha256Prefix": "a1b2c3d4e5f6",
    "category": "daily",
    "caption": "Evening walk in the park",
    "logFile": "people/me/logs/2026-12.md",
    "mediaType": "image"
  }
]
```

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | string | Unique media identifier. |
| `date` | string | ISO-8601 date (`YYYY-MM-DD`). |
| `originalName` | string | Original filename in device storage. |
| `sizeBytes` | integer | File size in bytes (used with name/hash for `MediaStore` recovery). |
| `sha256Prefix` | string | Prefix of the file's SHA-256 digest. |
| `category` | string | User-defined category label. |
| `caption` | string | Short text description. |
| `logFile` | string | Relative path to the related monthly log file. |
| `mediaType` | string | `"image"`, `"video"`, or `"audio"`. |

> Local `content://` URI mappings are kept separately on-device and never pushed to Git, so repository files stay portable across devices.

---

## 6. Cold Backup ZIP Archive

Exporting a cold backup creates a self-contained ZIP archive intended for offline storage (such as an external HDD or NAS):

```text
treeringlog-backup.zip
├── manifest.json
├── repo/
│   ├── family_tree.yaml
│   └── people/...
└── media/
    └── <person_id>/
        └── YYYY-MM-DD_<media_id>_<safe_original_name>
```

- **Compression:** Media entries use ZIP `STORED` (no re-compression) so large photos and 4K videos export quickly.
- **Encryption (Pro):** Optional password protection writes a standard **AES-256** encrypted ZIP (via zip4j), compatible with 7-Zip and modern archive tools.
- **Incremental mode (Pro):** Exports all `repo/` text files plus media items newer than the previous backup timestamp (with a 2-day safety overlap).

### `manifest.json`

```json
{
  "exportedAt": "2026-12-29T12:00:00Z",
  "incremental": false,
  "repoFilesCount": 6,
  "mediaCopiedCount": 42,
  "missingMedia": [],
  "files": [
    "repo/family_tree.yaml",
    "repo/people/me/profile.md",
    "media/me/2026-12-29_m_1735478100_IMG_20261229_211500.jpg"
  ]
}
```

- `missingMedia` lists any indexed media items whose original files could not be resolved during export (for example, deleted from the system gallery).

---

## 7. Stability & Compatibility

Breaking changes to this layout will be documented under a new specification version (e.g., `v2`). Existing archives remain plain UTF-8 text and standard ZIP files.
