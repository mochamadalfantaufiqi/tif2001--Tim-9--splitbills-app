# Issue #26 — Sentry DSN (FE & BE) & Uji E2E

## 1. Konfigurasi Environment / DSN
- **Frontend (`client`)**: Pasang variabel environment DSN di konfigurasi/deployment FE (misalnya `VITE_SENTRY_DSN` atau `SENTRY_DSN` sesuai setup klien).
- **Backend (`server`)**: Pasang variabel environment DSN di konfigurasi/deployment BE (misalnya `SENTRY_DSN`).
- **Catatan Keamanan**: Jangan meng-commit DSN asli maupun file `.env` rahasia ke branch Git.
