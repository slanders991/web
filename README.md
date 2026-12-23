# Ry.Universe — Portfolio Website

Website portfolio dan brand personal **Roy Subagya Santoso** (Ry.Universe_80): fiksi, fotografi, template, undangan digital, dan jasa pembuatan website.

Live: https://www.ry-universe.my.id/

## Fitur

- Halaman about, work/projects, blog (MDX), gallery, store, community, writer
- Konten terstruktur di `src/resources/` (konfigurasi Once UI + konten)
- SEO dasar: `sitemap.ts`, `robots.ts`

## Tech Stack

- Next.js (App Router) + React + TypeScript
- Once UI — basis template Magic Portfolio (`@once-ui-system/core`)
- MDX untuk konten (`next-mdx-remote`, gray-matter)
- Sass/Tailwind, Zustand, TanStack Query
- Biome + ESLint

## Menjalankan Lokal

```bash
npm install
npm run dev
```

Buka http://localhost:3000.

## Build

```bash
npm run build
npm start
```

## Catatan Keamanan

Jangan pernah commit file `.env` — gunakan `.env.local` (sudah masuk `.gitignore`) dan simpan secret di penyedia hosting.

## Tentang Saya

Backend / Fullstack Developer — NestJS, TypeScript, Next.js, PostgreSQL. Mahasiswa S1 Rekayasa Perangkat Lunak UPI. Terbuka untuk magang berbayar, full-time junior, dan freelance proyek (Jabodetabek / Bandung / remote).

- LinkedIn: https://www.linkedin.com/in/roy-subagya-santoso
- GitHub: https://github.com/slanders991
- Portfolio: https://www.ry-universe.my.id/
