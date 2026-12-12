---
project: kawiarnia-pod-lipa
health_status: needs-attention
---

## Dependency Health

### Lockfile

missing, package manager npm (`package.json` bez zależności i bez `package-lock.json`). Przy braku pliku blokady niczego nie zainstalowano.

### Security Audit

`npm audit --json`: nie da się wykonać, kod błędu ENOLOCK (polecenie wymaga pliku blokady); nic nie wysłano do bazy zagrożeń. `package.json` nie ma żadnych zależności (ani `dependencies`, ani `devDependencies`), więc nie ma czego audytować: 0 CRITICAL, 0 HIGH, 0 MODERATE, 0 LOW (z lektury manifestu, nie z narzędzia). Poza audytem: workflow wywołują `npx --yes wrangler@4`, wersja wranglera jest przypięta tylko do głównego numeru 4, więc pobiera się za każdym razem najnowsza 4.x (poza zakresem audytu, nie zbadane).

## Test Suite

Test runner: wbudowany `node --test` (skrypt `test` w `package.json`), testy w `test/strona.test.js` na `node:test` i `node:assert/strict`; brak osobnego pliku konfiguracji
Tests found: 3 (godziny otwarcia, menu, punkt zdrowia `/zdrowie`)
Uruchomienie: `npm test`. Przebieg w tym kroku (Node 26.13.0 na komputerze; `mise.toml` wskazuje Node 22, który nie jest jeszcze zainstalowany): 3 z 3 przechodzą, 0 niepowodzeń. Testy sprawdzają tylko tekst `strona/index.html` i odpowiedź `/zdrowie`; trasa `/zamow` i układ strony (ekran komputera i telefonu) nie mają testu. Testów w przeglądarce nie ma (brak Playwright i innego narzędzia).

## CI/CD

GitHub Actions: `.github/workflows/testy.yml` (pull requesty i `main`), `.github/workflows/start.yml` (po wysłaniu na `main` albo ręcznie: testy, potem wdrożenie na Cloudflare Workers), `.github/workflows/podglad.yml` (podgląd każdej gałęzi innej niż `main`, bez testów). Etapy: lint — brak; test — jest (`npm test` w `testy.yml` i `start.yml`, w `podglad.yml` brak); build — brak (nie ma kroku budowania); type check — brak; security — brak. Wszystkie workflow używają Node 22.

## Recommended Fixes

### 1. Brak pliku blokady (i zależności), wrangler bez przypiętej wersji

**Impact**: Budowy nie są powtarzalne: `npx --yes wrangler@4` pobiera za każdym razem aktualną 4.x, więc ta sama zmiana może wdrożyć się inaczej niż zbudowało ją sprawdzenie. Agent nie ma też czego audytować, a polecenie `npm ci` nie zadziała, dopóki nie ma pliku blokady.
**Severity**: medium
**Fix**: dopiero gdy pierwszy kawałek doda zależności (np. Playwright do testów w przeglądarce): `npm install --save-dev <pakiet>` i zacommitować `package-lock.json`, potem zmienić `## Verify` w `CLAUDE.md` na `npm ci && npm test`. Opcjonalnie dodać `wrangler` do `devDependencies` w przypiętej wersji i wywoływać go z `node_modules`, zamiast `npx --yes wrangler@4`.

### 2. Brak formatera i lintera

**Impact**: Nie ma automatycznego sprawdzenia stylu ani prostych błędów (nieużywane zmienne, literówki w nazwach), a projekt nie ma też typów, więc agent nie ma narzędzia, które wyłapie błąd przed testem. Wzmacnia to lukę „Typed: fail” z oceny technologii (`stack-assessment.md`).
**Severity**: medium
**Fix**: `npm install --save-dev eslint prettier` i skrypt `lint` w `package.json`; do czasu wprowadzenia ich przez kawałek roadmapy zostają zasady z `stack-assessment.md` (`// @ts-check` i JSDoc w nowym kodzie, test każdej nowej trasy).

### 3. Testy nie obejmują trasy `/zamow` ani układu strony

**Impact**: Zmiana przekierowania „Zamów na wynos” albo układu na telefonie przejdzie `npm test` bez ostrzeżenia, więc agent nie zweryfikuje tego, co gość widzi w kluczowym kroku. To ta sama luka co brak narzędzia do testów w przeglądarce w ocenie technologii.
**Severity**: medium
**Fix**: dopisać w `test/strona.test.js` test `worker.fetch(new Request("https://przyklad.invalid/zamow"), { ADRES_ZAMOWIEN: "https://atrapa.invalid" })` (status 302 i nagłówek `location`); testy w przeglądarce (Chromium, 1280×800 i 390×844) wprowadza pierwszy kawałek roadmapy.

### 4. Brak kroków lint, type check, security i build w CI; podgląd bez testów

**Impact**: CI sprawdza tylko `npm test`. W projekcie Factory polecenie `## Verify` biegnie przed scaleniem każdej zmiany, więc to nie blokuje pracy agenta; brak CI nie jest tu naprawą do zrobienia w tym kroku.
**Severity**: low
**Fix**: bez zmian w tym kroku (istniejących workflow nie zmieniamy); lint i type check dołączy kawałek, który wprowadzi te narzędzia.

### 5. Brak `.editorconfig` i `.env.example`

**Impact**: Edytory nie dostają wspólnych ustawień wcięć; ustawienia (`ADRES_ZAMOWIEN`) są w `wrangler.toml`, a sekrety Cloudflare w sekretach GitHuba, więc `.env.example` jest niepotrzebny.
**Severity**: low
**Fix**: dodać `.editorconfig` (UTF-8, końce linii LF, wcięcie 2 spacje); `.env.example` pominąć.

## Summary

**Werdykt: needs-attention.** Strona jest mała i działa: 3 testy `node --test` przechodzą, `.gitignore` istnieje, projekt nie ma zależności, więc nie ma podatności CRITICAL ani HIGH (audytu `npm audit` nie dało się uruchomić bez pliku blokady, a lektura manifestu pokazuje brak zależności). Brakuje pliku blokady, formatera i lintera oraz testów trasy `/zamow` i układu w przeglądarce; żaden z tych braków nie jest krytyczny ani wysoki. Polecenie sprawdzające zapisane w `CLAUDE.md` w `## Verify` to `npm test` (bez `npm ci`, bo plik blokady nie istnieje). Akceptacja przejęcia to „przejęcie bez przystosowania”: nie dopisano workflow publikacji, danych testowych ani sekcji `## Uruchomienie lokalne`, a istniejące workflow zostają bez zmian. Do rejestru ograniczeń nie dopisano nic nowego: żadna luka bezpieczeństwa nie wymaga wpisu przed produkcją.
