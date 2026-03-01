# Nema SmartCare • Medbot • Miky Robot — Axelera Project Challenge Submission

![NEMA](assets/logos/logo_nema.png) ![AtomC135](assets/logos/logo_atomc135.png)

**Project video:** https://youtu.be/AuaEN8rGLGA  
**Websites:** https://www.atomc135.com • https://www.ciaochili.it  
**Company:** Cocomint Srl (commercial name **AtomC135**)  
**Founder:** **Vito Traversa** — biochemist, kinesiologist, electronics & applied computing for human-centered systems

---

## Project overview
Nema–Medbot–Miky Robot is an **R&D healthcare project** focused on a privacy-aware assistant that can **see, understand, and respond** (voice + robotic actions) in professional environments.

**Challenge goal:** demonstrate an end-to-end edge flow **“Recognize → React”** and (where available) measure inference performance using **Axelera Metis2** on **Orange Pi 5 Plus**.

## Kit constraints & adopted solution
Axelera provided: **Orange Pi 5 Plus**, **Metis2** accelerator, and Wi‑Fi cameras. In our target scenario, Wi‑Fi cameras cannot be used (policy / reliability / isolation requirements).  
We therefore adopted a **micro‑camera on ESP32** for local acquisition and an edge-first stack designed for reliability and privacy.

## Stack (current demo / integration targets)
**Hardware**
- ESP32 micro‑camera (frames)
- Orange Pi 5 Plus (host SBC)
- Metis2 (M.2) accelerator (target acceleration layer)
- Audio I/O (speaker + mic; BT/USB)
- Miky robot base + actuators (in development)

**Software**
- OS: Armbian (Orange Pi)
- Vision inference: Voyager SDK + Metis2 (target / planned measurement in this repo)
- Local LLM: Ollama + Mistral (optional, depending on build status)
- TTS: Piper (voice “Lorenzo”)
- Orchestration: event → response → action

## End-to-end architecture (Recognize → React)
Acquisition → Pre‑process → Vision inference → Reasoning → Voice/Action  
See: `docs/PROJECT_SUMMARY.md`.

## Medbot + Nema (tabletop clinical assistant)
Medbot is a tabletop platform designed to support healthcare professionals during evaluation and follow‑up, powered by Nema AI (posture monitoring and additional parameters are in development).

## Miky Robot (service robotics interface)
Miky is the robotic embodiment for Nema–Medbot: voice-first interaction and assisted tasks (R&D). A vision event triggers an AI response and a local spoken output, then a robot action (or simulated action if motion HW is not ready).

## Metis2 benchmarking (template in this repo)
This repository includes a **benchmark template** to report:
- end-to-end FPS (camera → output)
- latency (p50/p95 where available)
- CPU/RAM usage
- input resolution and pipeline configuration

Files:
- `benchmarks/RESULTS_TEMPLATE.md`
- `benchmarks/logs/` (place logs/screenshots here when available)

## Public vs proprietary
**Public (this repo)**
- Project description, architecture, photos
- Submission links and presentations
- Benchmark templates and results table (IP-safe)

**Proprietary (not published)**
- Nema core AI (models, datasets, policies)
- Medbot clinical workflows and patient control modules
- Miky mechatronics/control firmware
- Sensitive data and clinical logs

## Pilot center & partnerships
We are working toward a **pilot center** with a clinic in the Province of **Brescia (Italy)**.  
We are seeking **technical partners**, **clinical partners**, and **sponsors/investors** to accelerate development.

---

### Contents
- `docs/PROJECT_SUMMARY.md` — full technical summary
- `presentations/` — final slides (EN/IT)
- `assets/` — logos and project images
- `benchmarks/` — results template and log folder
- `COMMUNITY_POST.md` — text ready for the Axelera Community submission

