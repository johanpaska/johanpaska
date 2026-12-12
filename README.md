## Johan Paska

Product-minded Software Engineer based in Bandung, Indonesia. I build production SaaS platforms, edge-native web apps, applied AI / Computer Vision systems, and local-first desktop tools — primarily with TypeScript, Next.js, Cloudflare Edge, Python, and Rust.

[hadirly.id](https://hadirly.id) · [creatorku.web.id](https://creatorku.web.id) · [johanpaska@gmail.com](mailto:johanpaska@gmail.com)

---

### Flagship Products

**[Hadirly](https://hadirly.id)** — B2B white-label digital invitation & QR guestbook platform for wedding organizers, event organizers, and venues. Built on Next.js 15 Edge and Cloudflare (Pages, Workers, D1, KV, R2) with multi-tenant subdomain routing, **<3s offline-capable QR check-in**, VIP arrival push alerts, and scroll-driven 3D cultural heritage templates.  
<sub><code>Private · Production</code> · <a href="https://github.com/johanpaska/hadirly-showcase">Architecture & Case Study →</a></sub>

**[Creatorku](https://creatorku.web.id)** — Two-sided creator-brand marketplace and campaign workspace for Indonesia. Unifies creator discovery with verified analytics, **AI Match**, AI brief generation, automated contracts, payment holding, 9:16 video draft review, payout tracking, and free creator storefronts on Next.js + OpenNext Cloudflare Workers.  
<sub><code>Private · Production</code> · <a href="https://creatorku.web.id/brand">Interactive Demo (Brand & Creator) →</a> · <a href="https://github.com/johanpaska/creatorku-showcase">Features & Architecture →</a></sub>

---

### Live Production & Selected Work

| Project | What it is & Key Impact | Stack | Access |
| :--- | :--- | :--- | :--- |
| **[Hadirly](https://hadirly.id)** | White-label digital invitation & QR guestbook SaaS with **<3s offline QR check-in** | Next.js 15, Cloudflare Edge, D1/KV/R2, GSAP, Theatre.js | `Live` · [Case Study](https://github.com/johanpaska/hadirly-showcase) |
| **[Creatorku](https://creatorku.web.id)** | Creator-brand marketplace with **AI Match**, automated contracts & payment holding | Next.js, OpenNext, Cloudflare Workers, AI Match | `Live` · [Case Study](https://github.com/johanpaska/creatorku-showcase) |
| **[Garis Wedding Planner](https://garisweddingplanner.web.id)** | Commercial wedding planning platform with SEO-first App Router & PWA | Next.js, TypeScript, Tailwind CSS | `Live` · Private |
| **[INLUX Photobooth](https://inlux.hadirly.id)** | Interactive photobooth showcase, template gallery & booking site | Astro 5, React 19, Tailwind v4, GSAP | `Live` · Private |
| **Outfitly Studio** | Local-first Windows desktop app (`.exe`/`.msi`) + Chrome Extension bridge for AI workflows | Tauri 2, Rust, SQLite, Next.js | `Desktop` · Private |
| **[KopiGrade](https://github.com/johanpaska/kopigrade)** | AI Arabica coffee bean grader: **97.1% mAP@50** multi-bean YOLO11s (ONNX) + **95.8% acc** custom CNN & Grad-CAM XAI, **91% test coverage** | Python, Flask, YOLO11s, ONNX Runtime, TFLite | `Open Source` |
| **[Stroke Risk AI](https://github.com/johanpaska/stroke-risk-ai)** | End-to-end stroke risk ML app: **91.2% accuracy / 0.85 Macro F1** (HistGradientBoosting + SMOTE, 6-model benchmark on **50k records**) | Python, scikit-learn, SMOTE, Streamlit | `Open Source` |
| **[Facial Expression AI](https://github.com/johanpaska/facial-expression-ai)** | Real-time 7-class emotion recognition via custom PyTorch CNN (FER2013), OpenCV multi-face detection & 6-page Streamlit dashboard | Python, PyTorch, OpenCV, Streamlit, SQLite | `Open Source` |
| **[Rupiah Currency Vision AI](https://github.com/johanpaska/rupiah-currency-vision)** | Real-time Indonesian Rupiah banknote detector & auto cash counter with **FastAPI REST API** (`POST /detect`) & WebRTC Canvas | Python, FastAPI, Ultralytics YOLO, WebRTC | `Open Source` |
| **[Yunamu Coffee](https://github.com/johanpaska/yunamu-coffee)** | QR table self-ordering & real-time Kitchen Display System (KDS) with Server-Sent Events | Next.js 15, Cloudflare Workers, D1, SSE | `Open Source` |
| **[SmartFarm](https://github.com/johanpaska/smart-farm)** | Precision dairy farming IoT telemetry & AI Copilot dashboard (ESP32 mesh) | HTML, CSS, Tailwind CSS, JavaScript | `Open Source` |
| **[AR System](https://github.com/johanpaska/ar-system-pbo)** | Accounts Receivable REST API with layered clean architecture | Kotlin, Ktor, REST API | `Open Source` |

<details>
<summary>More systems &amp; builds</summary>

- **3D Interactive Invitation Engine** — Scroll-driven spatial 3D invitations with Indonesian cultural heritage scenes, HTTP/2 103 Early Hints WebP preload pipelines, and Theatre.js/GSAP choreography.
- **Bukutamu.co** — Dedicated white-label event & digital guestbook deployment on Cloudflare Pages, D1, KV, and R2.
- **Automated Media & Carousel Pipeline** — Worker-driven programmatic content rendering and social workflow tooling.
- **Applied Computer Vision & Local Tooling** — ResNet-50 / CNN transfer learning experiments, lightweight Sales CRM, and programmatic SVG tooling.

</details>

---

### Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Frontend & UI** | <picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts%2Cjs%2Cnextjs%2Creact%2Castro%2Ctailwind%2Chtml%2Ccss%2Cfigma&theme=dark" /><source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=ts%2Cjs%2Cnextjs%2Creact%2Castro%2Ctailwind%2Chtml%2Ccss%2Cfigma&theme=light" /><img alt="TypeScript, JavaScript, Next.js, React, Astro, Tailwind CSS, HTML, CSS, Figma" src="https://skillicons.dev/icons?i=ts%2Cjs%2Cnextjs%2Creact%2Castro%2Ctailwind%2Chtml%2Ccss%2Cfigma&theme=light" height="36" /></picture> |
| **Edge & Backend** | <picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cloudflare%2Cworkers%2Csupabase%2Cnodejs%2Ckotlin%2Cktor%2Cpython%2Csqlite&theme=dark" /><source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cloudflare%2Cworkers%2Csupabase%2Cnodejs%2Ckotlin%2Cktor%2Cpython%2Csqlite&theme=light" /><img alt="Cloudflare, Workers, Supabase, Node.js, Kotlin, Ktor, Python, SQLite" src="https://skillicons.dev/icons?i=cloudflare%2Cworkers%2Csupabase%2Cnodejs%2Ckotlin%2Cktor%2Cpython%2Csqlite&theme=light" height="36" /></picture> |
| **Desktop, AI & Tools** | <picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=rust%2Ctauri%2Cpytorch%2Cgit%2Cgithubactions%2Clinux%2Cpostman&theme=dark" /><source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=rust%2Ctauri%2Cpytorch%2Cgit%2Cgithubactions%2Clinux%2Cpostman&theme=light" /><img alt="Rust, Tauri, PyTorch, Git, GitHub Actions, Linux, Postman" src="https://skillicons.dev/icons?i=rust%2Ctauri%2Cpytorch%2Cgit%2Cgithubactions%2Clinux%2Cpostman&theme=light" height="36" /></picture> |

<sub>Also working with: Cloudflare D1 / KV / R2 · OpenNext · YOLO11 · ONNX Runtime · TensorFlow Lite · scikit-learn · OpenCV · FastAPI · Flask · Streamlit · GSAP · Framer Motion · Theatre.js · Gemini API · Web Push VAPID · FFmpeg · Chrome Extensions</sub>
