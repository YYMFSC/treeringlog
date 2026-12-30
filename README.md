# TreeRingLog

![Status](https://img.shields.io/badge/status-Android%20beta-1F3857?style=flat-square)
![Data Spec](https://img.shields.io/badge/data%20spec-v1-AD7D32?style=flat-square)

**A local-first life log and personal archive stored as plain Markdown.** Built for parents, journalers, and anyone who wants decades of memories readable without a cloud service, subscription, or vendor lock-in.

> **Source notice:** This repository publishes the **open data format specification**, documentation, product homepage, and issue tracker for TreeRingLog. The Android application itself (`io.github.yymfsc.treeringlog`) is **closed-source commercial software**.

- **Homepage:** <https://yymfsc.github.io/treeringlog/>
- **Data format spec:** [DATA_FORMAT.md](./DATA_FORMAT.md)
- **Privacy policy:** <https://yymfsc.github.io/treeringlog/privacy.html>
- **Terms of use:** <https://yymfsc.github.io/treeringlog/terms.html>
- **Download:** Google Play _(link coming soon)_

---

## Core Design Principles

- **Zero Server** — No TreeRingLog backend, no user accounts, no telemetry. If we disappear tomorrow, your app keeps running offline.
- **Plain Markdown** — Every profile and monthly journal is human-readable UTF-8 Markdown with YAML frontmatter and JSON metadata.
- **Zero-Copy Media** — Photos and videos stay in your phone's system gallery. TreeRingLog stores lightweight index metadata and re-links files via `MediaStore` if Android rotates URIs.
- **BYOK AI** — Optional AI distillation and memory search call your own API key (Gemini or OpenAI-compatible) directly from the device. No hidden markup or AI subscription.

---

## Antifragile Storage Layout

Your archive is just a folder you can open in Obsidian, VS Code, any text editor, or feed directly to a future AI:

```text
family-memory-repo/
├── family_tree.yaml
└── people/
    ├── me/
    │   ├── profile.md
    │   ├── media_index.json
    │   └── logs/
    │       ├── 2026-11.md
    │       └── 2026-12.md
    └── son/
        ├── profile.md
        ├── media_index.json
        └── logs/
            └── 2026-12.md
```

Sample `people/me/profile.md`:

```markdown
---
id: me
name: Dad
relation: Self
created_at: 2026-12-29
---

# Dad (Self)

## Profile
- Prefers low-friction voice notes and local-first backups.
```

Cold backup ZIP exports include `repo/`, original media under `media/<personId>/` (stored uncompressed with `STORED` so 4K video stays fast), and a `manifest.json` inventory. Pro supports AES-256 encrypted ZIPs compatible with 7-Zip.

See [DATA_FORMAT.md](./DATA_FORMAT.md) for the complete specification.

---

## Optional: Sync to Your Own Private GitHub Repo (3 Steps)

You do **not** need to fork or copy this repository. TreeRingLog creates all archive files automatically.

1. **Create an empty Private repo** on GitHub (e.g., `family-memory-repo`). Make sure visibility is set to **Private**. Do not add a README or `.gitignore`.
2. **Create a Fine-grained PAT:** GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token → **Only select repositories** (pick only that private repo) → Repository permissions → **Contents: Read and write**.
3. **Connect in TreeRingLog:** Settings → GitHub Sync → enter your **Token**, **Owner** (username), **Repo**, and **Branch** (`main`) → **Save** → **Push**.

---

## Network Transparency & Zero Trackers (Verify It Yourself)

TreeRingLog contains **zero analytics, ad, crash-reporting, or telemetry SDKs** (only AndroidX, OkHttp, Coil, and zip4j).

- **Works offline in Airplane Mode:** Capture, search, view photos, and export cold backup ZIPs without any network connection.
- **Only 3 optional network endpoints** (triggered solely when you configure or tap them):
  - `generativelanguage.googleapis.com` (or your own OpenAI-compatible Base URL) — only when you add an API key and use AI.
  - `api.github.com` — only when you add a GitHub PAT and tap Push/Pull.
  - `yymfsc.github.io` — only when you manually tap **Check Update**.
- **Audit it yourself:** Inspect traffic anytime with RethinkDNS, NetGuard, or PCAPdroid.

---

## Standard vs. Pro

No recurring subscriptions. Personal daily logging stays free forever; Pro is a single one-time purchase.

| Capability | Standard (Free) | Pro (One-Time) |
| :--- | :---: | :---: |
| Quick capture (full-screen editor, 6 templates, auto-draft) | Yes | Yes |
| One-tap photo / video capture & zero-copy media library | Yes | Yes |
| Launcher shortcuts & home screen Quick Action Widget | Yes | Yes |
| Calendar view, full-text & `#tag` search | Yes | Yes |
| `MediaStore` auto-relink for expired URIs / device migration | Yes | Yes |
| Optional GitHub private repo sync & full backup ZIP | Yes | Yes |
| Basic AI chat (`profile.md` + current month) & Markdown capture | Yes | Yes |
| Cross-year AI memory retrieval with matched media cards | — | Yes |
| External AI profile bridge (formatted prompt + `.md` import) | — | Yes |
| 3 additional dual-mode themes (Forest, Terracotta, Monochrome) | — | Yes |
| Biometric / passcode app lock (files remain plain Markdown) | — | Yes |
| Incremental backup & AES-256 encrypted cold backup ZIP | — | Yes |
| One-tap incremental mirror sync to folder / external drive | — | Yes |
| Yearly A4 printable PDF keepsake export | — | Yes |
| "On This Day" memory cards | — | Yes |

---

## Why I Built This

I wanted a 20-year digital time capsule for my family that didn't depend on a startup staying funded or a cloud platform keeping my subscription rate fair. Plain text files written decades ago still open in seconds today. TreeRingLog wraps that durability in a fast mobile capture flow so recording a memory takes five seconds—and owning it takes zero effort.

---

## Feedback & Contact

- **Bug reports & feature requests:** [Open a GitHub Issue](https://github.com/YYMFSC/treeringlog/issues)
- **Email:** [shencui78@gmail.com](mailto:shencui78@gmail.com)
- **Roadmap:** Quarterly/yearly `profile.md` distillation with diff preview, rich-text quick toolbar, and custom capture templates.
