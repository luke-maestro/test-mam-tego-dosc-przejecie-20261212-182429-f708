---
project: Kawiarnia Pod Lipą
agent_readiness: ready-with-compensation
---

## Stack Components

- Language and runtime: JavaScript (moduły ES, `"type": "module"`), Node 22 w workflow CI (`.github/workflows/*.yml`, `node-version: 22`); `package.json` nie ma pola `engines`, nie ma `.nvmrc`
- Runtime aplikacji: Cloudflare Workers, `compatibility_date = "2026-12-01"` (`wrangler.toml`)
- Framework: brak; goły Worker z jedną funkcją `fetch` (`src/index.js`), strona statyczna serwowana z `strona/` przez powiązanie `ASSETS` (`wrangler.toml`)
- Strona: `strona/index.html` i `strona/styl.css`, zwykły HTML i CSS, bez JavaScriptu po stronie przeglądarki
- Database: brak (`package.json` bez zależności, brak połączeń w kodzie)
- Build tool: brak (brak kroku budowania; `wrangler deploy` wysyła pliki wprost)
- Test runner: wbudowany `node --test` (`package.json`, skrypt `test`), testy w `test/strona.test.js` na `node:test` i `node:assert/strict`
- Browser test tool: brak (PRD wymaga testów w Chromium, ale projekt ich dziś nie ma)
- Package manager: npm (`package.json`, `npm test` w README i CI); brak lockfile i brak zależności
- CI: GitHub Actions: `testy.yml` (testy na pull requestach i `main`), `start.yml` (testy i wdrożenie po wysłaniu na `main` albo ręcznie z polem `commit`), `podglad.yml` (podgląd każdej gałęzi innej niż `main`)
- Deployment: Cloudflare Workers przez `npx --yes wrangler@4 deploy` (`start.yml`), podgląd przez `npx --yes wrangler@4 preview` (`podglad.yml`); wersja wranglera nie jest przypięta poza głównym numerem 4
- External services: konto Cloudflare (sekrety GitHuba `CLOUDFLARE_API_TOKEN` i `CLOUDFLARE_ACCOUNT_ID`, w workflow), osobna usługa zamówień pod `ADRES_ZAMOWIEN` (`wrangler.toml`, adresy `.example.com`); bez kluczy w repozytorium

## Quality Gate Assessment

| Gate | Result | Evidence |
|---|---|---|
| Typed | fail | JavaScript bez TypeScript: brak `tsconfig.json` i `jsconfig.json`, brak `// @ts-check` w `src/index.js`, brak typów i sprawdzania typów w `package.json` (nie ma żadnych zależności) |
| Convention-based | partial | Cloudflare Workers narzuca tylko punkt wejścia (`main` w `wrangler.toml`) i katalog zasobów (`[assets]`), a routing to ręczne `if` na `url.pathname` w `src/index.js`; układ plików jest prosty i opisany w `README.md` (zdanie o `strona/` i `src/index.js`), ale nie ma pliku z konwencjami dla agenta poza `CLAUDE.md` Factory |
| Popular in training data | pass | JavaScript i `node:test` są wszędzie w danych treningowych; API Workera (`export default { fetch }`, `Response.redirect`, `env.ASSETS.fetch`) to najczęściej opisywany wzorzec Cloudflare Workers |
| Well-documented | pass | Oficjalna, wersjonowana dokumentacja Cloudflare Workers (`developers.cloudflare.com/workers`), wranglera i `node:test` (`nodejs.org/api/test.html`); uwaga: `wrangler preview` (`podglad.yml`) to nowsza, mniej opisana funkcja |

## Recommended Rule Files

Typed nie przechodzi: agent nie ma kompilatora, który wyłapie literówkę w nazwie ustawienia (`env.ADRES_ZAMOWIEN`) albo zły kształt odpowiedzi, więc to musi zrobić test. Plik `.claude/rules/typy-workera.md`, gotowy do wklejenia:

```markdown
---
paths:
  - "src/**/*.js"
  - "test/**/*.js"
---

- Kod to JavaScript (moduły ES, bez TypeScript); nie dodawaj kroku budowania ani nowych zależności bez potrzeby.
- Worker w `src/index.js` ma jedną funkcję `fetch(request, env)`. `env` ma dokładnie dwa pola: `ADRES_ZAMOWIEN` (tekst z `[vars]` i `[previews.vars]` w `wrangler.toml`) i `ASSETS` (powiązanie ze `strona/`). Nowe ustawienie dopisuj najpierw w obu blokach `wrangler.toml`, potem czytaj z `env`.
- Każda trasa to odpowiedź `Response` z jawnym `status` i `content-type` (jak `/zdrowie`: tekst `ok`, `text/plain; charset=utf-8`).
- Dodaj `// @ts-check` na górze pliku, który dostaje nowy kod, i opisz funkcję w JSDoc (`@param {Request} request`, `@param {{ADRES_ZAMOWIEN: string, ASSETS: {fetch: typeof fetch}}} env`). Nie dodawaj `typescript` do `package.json` bez zgody właściciela.
- Każdą nową trasę albo ustawienie pokryj testem w `test/strona.test.js` przez `worker.fetch(new Request(...), env)` z atrapą `env`; test sprawdza status, nagłówki i treść.
```

Convention-based jest częściowe: trasy to ręczne `if` w jednym pliku, więc kolejność i miejsce nowych tras trzeba ustalić. Plik `.claude/rules/uklad-projektu.md`, gotowy do wklejenia:

```markdown
---
paths:
  - "src/**"
  - "strona/**"
  - "wrangler.toml"
  - ".github/workflows/**"
---

- Strona gościa to statyczne pliki w `strona/` (`index.html`, `styl.css`), serwowane przez `env.ASSETS.fetch(request)`; nie dodawaj tam nic, co zbiera dane gości (strona dziś nie ma formularzy ani bazy).
- Trasy Workera są w `src/index.js` w kolejności: `/zdrowie`, `/zamow`, na końcu reszta ze `strona/`. Nowa trasa idzie przed ostatnie `return env.ASSETS.fetch(request)`, każda ze sprawdzeniem `url.pathname`.
- `/zdrowie` odpowiada `ok` (200), a `/zamow` przekierowuje 302 pod `env.ADRES_ZAMOWIEN`; adres produkcji i podglądu jest w `wrangler.toml` (`[vars]` i `[previews.vars]`) i zostaje, dopóki właściciel nie poda prawdziwego.
- Testy: `npm test` (`node --test`), pliki `test/*.test.js` na `node:test`; nowy test dopisuj w tym katalogu, bez nowych narzędzi do testów, chyba że kawałek roadmapy wprost je wprowadza.
- Wdrożenie robi tylko `.github/workflows/start.yml` po wysłaniu na `main`; podgląd gałęzi robi `podglad.yml`. Nie uruchamiaj `wrangler deploy` ani `wrangler preview` z komputera i nie zapisuj kluczy Cloudflare w repozytorium (są w sekretach GitHuba).
```

Popular i Well-documented przechodzą, więc dla nich nie ma pliku zasad.

## Summary

Werdykt: `ready-with-compensation`. Stos jest mały i dobrze znany modelowi (JavaScript, Cloudflare Workers, `node:test`, oficjalna dokumentacja), a cały kod to jeden plik Workera i dwa pliki strony. Luki to brak typów i luźne konwencje (trasy jako ręczne `if`), a ich wyrównaniem są dwa pliki zasad wyżej oraz testy każdej nowej trasy. Stos jest własnością właściciela i zostaje: ta ocena niczego nie zmienia ani nie proponuje zmiany technologii.
