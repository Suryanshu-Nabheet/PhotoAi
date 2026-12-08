# PhotoAI

**Created by Suryanshu Nabheet**

Train your own image model from 10 photos and generate images in preset styles. Built with Next.js, Clerk for authentication, and FAL.ai for image models.

---

## Instant Setup

### 1. Download & Install

```bash
git clone https://github.com/Suryanshu-Nabheet/PhotoAi.git
cd PhotoAi
pnpm install
```

### 2. Configure Secrets

```bash
cp .env.example .env
```

Edit `.env` and add your keys:

- **Clerk** (Authentication)
- **FAL.ai** (AI Engine)

### 3. Launch

```bash
pnpm dev
```

That's it. The entire database system is automated.
Open [http://localhost:3000](http://localhost:3000).

---

## Features

- **Custom face training**: Train your own LoRA models with 10 photos.
- **Preset styles**: 5 built-in styles (headshots, cinematic, fashion, and more).
- **Zero-Config Database**:
  - Automatically creates a local database on startup.
  - **No external setup required**.
  - All data stays on your machine (`db.json`).
- **Per-user isolation**: Clerk authentication, with trained models and images kept separate per user.

---

## Tech Architecture

- **Core**: Next.js 15, TypeScript, Tailwind CSS
- **AI Engine**: FAL.ai (Flux/Stable Diffusion)
- **Database**: Local JSON Database (db.json)
- **Auth**: Clerk

## Data Privacy & Storage

This application follows a **"Local-First, Cloud-Compatible"** storage policy.

- **Local**: By default, all trained models and images are stored in `db.json` on your machine. This file is **never committed** to Git.
- Only source code is tracked in Git; user data stays local.

---

## License

MIT — see [LICENSE](LICENSE).

Developed by Suryanshu Nabheet.
