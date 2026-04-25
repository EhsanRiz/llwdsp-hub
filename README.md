# LLWDSP III Project Hub

Static project hub for the **Lesotho Lowlands Water Development & Sanitation Project — Phase III** (LLWDSP III), AfDB-funded.

Deployed at: **https://llwdsp.4dcs.co.za**

## What lives here

A landing page that links the digital tools 4D Climate Solutions has built and hosts for the LLWDSP III Project Implementation Unit:

- **GRM** — Grievance Redress Mechanism (live) — `https://grm.llwdsp.4dcs.co.za`
- **CIMS** — Compensation Information Management System (coming 2026)
- **RAP Tracker** — Resettlement Action Plan monitor (planned)

## Hosting

- **Code:** GitHub `EhsanRiz/llwdsp-hub`
- **Deploy:** Render static site, auto-deploys from `main`
- **DNS:** Cloudflare CNAME `llwdsp` → Render hostname (DNS-only, grey cloud)
- **SSL:** Let's Encrypt via Render

## Stack

Plain static HTML/CSS/JS. No build step. Just push to `main` and Render redeploys.
