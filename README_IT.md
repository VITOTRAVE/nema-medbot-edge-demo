# Nema SmartCare • Medbot • Miky Robot — Submission Axelera Project Challenge

![NEMA](assets/logos/logo_nema.png) ![AtomC135](assets/logos/logo_atomc135.png)

**Video progetto:** https://youtu.be/AuaEN8rGLGA  
**Siti ufficiali:** https://www.atomc135.com • https://www.ciaochili.it  
**Società:** Cocomint Srl (nome commerciale **AtomC135**)  
**Founder:** **Vito Traversa** — biochimico, chinesiologo, elettronica e informatica applicata a sistemi human‑centered

---

## Panoramica
Nema–Medbot–Miky Robot è un progetto **in Ricerca & Sviluppo** orientato all’ambito sanitario: un assistente privacy‑aware capace di **vedere, comprendere e rispondere** (voce + azioni robotiche) in contesti professionali.

**Obiettivo challenge:** dimostrare un flusso edge end‑to‑end **“Recognize → React”** e, ove possibile, misurare prestazioni di inferenza usando **Axelera Metis2** su **Orange Pi 5 Plus**.

## Vincoli del kit & soluzione adottata
Axelera ha fornito: **Orange Pi 5 Plus**, acceleratore **Metis2** e telecamere Wi‑Fi. Nel nostro scenario d’uso le telecamere Wi‑Fi non sono utilizzabili (policy / affidabilità / isolamento rete).  
Abbiamo quindi adottato una **micro‑camera su ESP32** per acquisizione locale e uno stack edge‑first per affidabilità e privacy.

## Stack (demo attuale / target integrazione)
**Hardware**
- ESP32 micro‑camera (frame)
- Orange Pi 5 Plus (SBC)
- Metis2 (M.2) (layer target di accelerazione)
- Audio I/O (speaker + mic; BT/USB)
- Base Miky + attuatori (in sviluppo)

**Software**
- OS: Armbian (Orange Pi)
- Vision inference: Voyager SDK + Metis2 (target / misure pianificate in questo repo)
- LLM locale: Ollama + Mistral (opzionale)
- TTS: Piper (voce “Lorenzo”)
- Orchestrazione: evento → risposta → azione

## Architettura end‑to‑end (Recognize → React)
Acquisizione → Pre‑process → Inferenza visione → Reasoning → Voce/Azione  
Vedi: `docs/PROJECT_SUMMARY.md`.

## Medbot + Nema (piattaforma da tavolo)
Medbot è una piattaforma da tavolo a supporto dello specialista durante valutazione e follow‑up, alimentata da Nema AI (monitoraggio postura e altri parametri in sviluppo).

## Miky Robot (interfaccia robotica)
Miky è l’incarnazione robotica di Nema–Medbot: interazione voice‑first e task assistiti (R&D). Un evento di visione attiva la risposta AI e l’output vocale locale, poi un’azione del robot (o simulata se la motion HW non è pronta).

## Benchmark Metis2 (template)
Il repository include un template per riportare:
- FPS end‑to‑end (camera → output)
- latenza (p50/p95 se disponibile)
- uso CPU/RAM
- risoluzione input e configurazione pipeline

File:
- `benchmarks/RESULTS_TEMPLATE.md`
- `benchmarks/logs/` (log/screenshot quando disponibili)

## Pubblico vs proprietario
**Pubblico (questo repo)**
- descrizione progetto, architettura, foto
- link submission e presentazioni
- template benchmark e tabella risultati (IP‑safe)

**Proprietario (non pubblicato)**
- core Nema (modelli, dataset, policy)
- workflow clinici Medbot e moduli di controllo paziente
- meccatronica/firmware controllo Miky
- dati sensibili e log clinici

## Centro pilota & partnership
In fase di avvio accordi per un **centro pilota** con una clinica in Provincia di **Brescia**.  
Ricerca di **partner tecnici**, **partner clinici** e **sponsor/investitori**.

---

### Contenuti
- `docs/PROJECT_SUMMARY.md` — sintesi tecnica completa
- `presentations/` — slide finali (EN/IT)
- `assets/` — loghi e immagini progetto
- `benchmarks/` — template risultati e cartella log
- `COMMUNITY_POST.md` — testo pronto per Axelera Community

