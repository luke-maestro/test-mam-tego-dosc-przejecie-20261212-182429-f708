---
project_name: kawiarnia-pod-lipa
hints:
  language_family: js
  team_size: solo
  deployment_target: cloudflare-workers
  ci_provider: github-actions
  ci_default_flow: auto-deploy-on-merge
  bootstrapper_confidence: best-effort
  path_taken: custom
  quality_override: false
  self_check_answers: null
  has_auth: false
  has_payments: false
  has_realtime: false
  has_ai: false
  has_background_jobs: false
---

## Why this stack

Strona kawiarni to istniejący projekt właściciela i jego technologia zostaje: JavaScript w modułach ES na Node 22 (workflow CI, przypięty w `mise.toml`), Worker na Cloudflare Workers (`src/index.js`, ustawienia w `wrangler.toml`) i statyczna strona HTML i CSS w `strona/`, bez bazy danych, kroku budowania i zależności. Zmiany budują się na tym kodzie. Testy uruchamia wbudowany `node --test` poleceniem `npm test` (pliki `test/*.test.js` na `node:test`), a testów w przeglądarce projekt dziś nie ma. Wdrożenie z `main` po testach robi `.github/workflows/start.yml` przez wrangler, a podgląd innych gałęzi `.github/workflows/podglad.yml`. Ocena stosu z lukami (brak typów, trasy jako ręczne `if`) i ich wyrównaniem jest w `context/foundation/stack-assessment.md`.
