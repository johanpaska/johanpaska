<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="Johan Paska — Product Engineer" src="./assets/header-light.svg" width="100%" />
</picture>

[hadirly.id](https://hadirly.id) · [Architecture Case Study](https://github.com/johanpaska/hadirly-showcase) · [Email](mailto:johanpaska@gmail.com)

---

### Live Production & Flagship Products

Commercial platforms, client websites, and native desktop software running in production. Proprietary source code remains private.

| Project | Overview | Stack | Status |
| :--- | :--- | :--- | :--- |
| **[Hadirly](https://hadirly.id)**<br/><sub>[Architecture Case Study](https://github.com/johanpaska/hadirly-showcase)</sub> | White-label B2B digital invitation & QR guestbook platform for WO, EO, and event venues. Multi-tenant subdomain routing, <3s offline-capable check-in, live greeting display, Web Push VIP alerts, and scroll-driven 3D heritage templates. | Next.js 15 Edge, TypeScript, Cloudflare Pages/D1/KV/R2, GSAP, Theatre.js, Gemini AI | Private · Production |
| **[GIVI Digital](https://gividigital.com)** | Multi-brand white-label deployment built on the event platform engine — 120+ themes, 5-language support, AI guest concierge, seating plan, private PIN lock, and Bluetooth mini thermal printer support. | Next.js 15, Cloudflare D1/KV/R2, Web Push VAPID, Resend | Private · Production |
| **[Garis Wedding Planner](https://garisweddingplanner.web.id)** | Commercial web platform for full planning, partial planning, and wedding day coordination with SEO-first rendering, PWA manifest, and structured public/internal routing. | Next.js App Router, TypeScript, Tailwind CSS | Private · Production |
| **[INLUX Photobooth](https://inlux.hadirly.id)** | Interactive showcase, package catalog, template gallery, and booking flow built for a commercial photobooth studio. | Astro 5, React 19, Tailwind CSS v4, GSAP, Framer Motion | Private · Production |
| **Outfitly Studio** | Local-first Windows desktop studio (`.exe`/`.msi`) for fashion affiliate curation and AI-assisted OOTD content generation, paired with a Chrome Extension over a local HTTP bridge. | Tauri 2, Rust, SQLite (`rusqlite`), Next.js, Chrome Extension | Private · Desktop |

---

### Open Source & Engineering Repositories

Public codebases covering edge full-stack applications, IoT telemetry UI, backend architecture, and system design documentation.

| Repository | Summary | Primary Stack |
| :--- | :--- | :--- |
| **[hadirly-showcase](https://github.com/johanpaska/hadirly-showcase)** | Public architecture overview, Mermaid system diagrams, and engineering case study for the Hadirly multi-tenant Cloudflare Edge platform *(no proprietary source code)*. | Architecture, Cloudflare Edge, Docs |
| **[yunamu-coffee](https://github.com/johanpaska/yunamu-coffee)** | QR table self-ordering web app and real-time Kitchen Display System (KDS) featuring SSE order tracking, Bar/Kitchen station routing, printable QR table tents, and PDF receipts. | Next.js 15, TypeScript, Cloudflare Workers, D1, SSE |
| **[smart-farm](https://github.com/johanpaska/smart-farm)** | Precision dairy farming telemetry dashboard and IoT node monitoring UI designed around an ESP32 mesh architecture and Bento layout. | HTML, CSS, Tailwind CSS, JavaScript |
| **[ar-system-pbo](https://github.com/johanpaska/ar-system-pbo)** | Accounts Receivable (AR) REST API implementing layered clean architecture (API/DTO, Domain/Service, Repository, DI) for customer, invoice, and payment allocation lifecycles. | Kotlin, Ktor, REST API |

<details>
<summary><strong>More systems, internal pipelines &amp; engineering builds</strong></summary>

<br/>

- **3D Interactive Invitation Engine** — Scroll-driven spatial 3D web invitations with fine-art Indonesian cultural heritage scenes, WebP preload pipelines (HTTP/2 103 Early Hints), and Theatre.js/GSAP choreography.
- **Bukutamu.co** — Dedicated multi-tenant event & digital guestbook deployment engineered on Cloudflare Pages, D1, KV, and R2.
- **Automated Media & Carousel Pipeline** — Worker-driven programmatic content rendering and social media workflow system.
- **Applied Computer Vision & Local Tooling** — ResNet-50 / CNN transfer learning experiments, lightweight Sales CRM, and programmatic SVG generation utilities.

</details>

---

### Technical Stack

- **Web & Motion:** TypeScript, Next.js (App Router & Edge Runtime), React, Astro, Tailwind CSS, GSAP, Framer Motion, Theatre.js
- **Cloudflare Edge & Backend:** Cloudflare Workers / Pages, D1 (SQLite), KV, R2, Supabase, Kotlin / Ktor, Python
- **Desktop & Systems:** Tauri 2, Rust, SQLite (`rusqlite`), Chrome Extensions, PWA / Service Workers, Web Push VAPID
- **AI & Media Pipelines:** Gemini API, Transfer Learning (ResNet-50 / CNN), FFmpeg, Programmatic Asset Pipelines

---

### Focus

- Designing low-latency, cost-efficient multi-tenant architectures on Cloudflare Edge.
- Building software that stays fast and dependable in real-world operations — live events, F&B kitchens, and local-first desktop workflows.
