<p align="center">
  <img src="FishLab.png" alt="Fish Lab" width="140"/>
</p>p>

<h1 align="center">Fish Lab</h1>h1>
<p align="center"><strong>A SaaS-ready, multi-tenant food ordering & delivery platform — built end-to-end as an independent project.</strong>strong></p>p>

---

> **About this project.** Fish Lab is a personal project / working prototype I designed and built from the ground up to exercise a modern, full-stack, cloud-deployed architecture. The source code is private; this repository documents the **design and the product**.
>
> ## What it is
>
> A single platform that runs an entire ordering-to-kitchen operation for multiple restaurants (tenants) from one deployment:
>
> - **Customer web app** — browse a restaurant's menu by category, add to cart, and order.
> - - **Restaurant admin** — live orders dashboard, inventory, receiving, waste, reservations, and payment verification.
>   - - **Kitchen Mode** — a real-time kitchen display with auto-print and audible/desktop notifications for new orders.
>     - - **Driver & customer mobile apps** — cross-platform (iOS & Android) built with React Native + Expo.
>       - - **Bilingual (English / Arabic)** throughout, including Arabic item names.
>         -
>         - ## Architecture at a glance
>         -
>         - | Layer | Technology |
>         - |---|---|
>         - | **Backend** | ASP.NET Core (C#) REST API |
>         - | **Database** | PostgreSQL |
>         - | **Real-time** | SignalR — live order/kitchen sync across dashboards |
>         - | **Mobile** | React Native + Expo (managed build pipeline) |
>         - | **Web** | Responsive customer + admin/kitchen front ends |
>         - | **Payments** | Gateway integration with secure webhook callbacks + **HMAC signature verification**; manual InstaPay transfer-proof verification workflow |
>         - | **Packaging** | Docker |
>         - | **Hosting** | Fly.io (micro-PaaS) with volume management and app + database monitoring |
>         -
>         - ### Design highlights
>         -
>         - - **Multi-tenancy** — one deployment serves many independent restaurants/branches, each with its own menu, inventory, and staff.
>           - - **Real-time everywhere** — SignalR pushes new orders straight to the kitchen display and admin dashboards; no refresh needed.
>             - - **Operational depth** — beyond ordering: inventory units with weight tracking, receiving, waste, reservations, and an overdue-order SLA indicator.
>               - - **Payment integrity** — automated HMAC verification of gateway webhooks, plus a manual review queue for local InstaPay bank-transfer proofs.
>                 - - **Internationalization** — full EN/AR bilingual UI, including right-to-left support and Arabic product names.
>                   -
>                   - ## Screenshots
>                   -
>                   - > Sample tenant: "New Cairo Seafood" — no real customer or payment data is shown.
>                     >
>                     > The customer menu, live-orders dashboard, real-time Kitchen Mode, and inventory management screens are available on request.
>                     >
>                     > ## Tech stack
>                     >
>                     > `C#` · `.NET / ASP.NET Core` · `PostgreSQL` · `SignalR` · `React Native` · `Expo` · `Docker` · `Fly.io` · `REST` · `HMAC` · `i18n (EN/AR)`
>                     >
>                     > ---
>                     >
>                     > <sub>Built and maintained by <a href="https://github.com/nadersam">Nader Galal</a> — Enterprise Software Architect. Source code is private; this page documents the architecture and product design.</sub></strong>
