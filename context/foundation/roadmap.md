---
project: Kawiarnia Pod Lipą
version: 1
status: draft
created: 2026-12-12
updated: 2026-12-12
prd_version: 1
---

# Roadmap: Kawiarnia Pod Lipą

> Derived from `context/foundation/prd.md` (v1). Items in dependency order; the table is the index.

Przejęcie istniejącej strony: PRD niczego nie zmienia w zachowaniu, więc roadmapa ma jeden kawałek, który dokłada to, co Factory dokłada do repozytorium (pozycje `[new]` z `## Scope of Change`), i pilnuje tego, co zostaje (`[preserved]` i `## Constraints & Compatibility`). Zmiany właściciela (nowa pozycja w menu, inne godziny, prawdziwy adres zamówień) nie wchodzą do roadmapy przejęcia: idą po przejęciu zwykłą drogą zmiany. Wdrożenia i hostingu w roadmapie nie ma: strona publikuje się dziś z `main` po testach (`.github/workflows/start.yml`) i zostaje tam, gdzie jest.

## At a glance

| ID   | Change ID                       | Outcome (user can …)                                                                                                                  | Prerequisites | PRD refs                                    | Status |
| ---- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------- | ------------------------------------------- | ------ |
| S-01 | testy-dzisiejszego-zachowania   | owner can change the site knowing that tests in Chromium (1280×800 and 390×844) guard what guests see and do today, and run the project from README | —             | US-01, US-02, FR-001, FR-002, FR-003, FR-004 | ready |

## Foundations

(Brak. Szkielet, plik `mise.toml`, polecenie sprawdzające w `CLAUDE.md` i zabezpieczenia w `.claude/` są już w repozytorium; narzędzie testów w przeglądarce pojawia się w pierwszym kawałku, który go potrzebuje.)

## Slices

### S-01: Testy dzisiejszego zachowania strony i opis uruchomienia

- **Outcome:** owner can change the site knowing that tests in Chromium (1280×800 and 390×844) guard what guests see and do today: the name and tagline, opening hours, the four menu items with prices, the „Zamów na wynos” link and its redirect, and `/zdrowie`; anyone can start the project and its tests from `README.md`.
- **Change ID:** testy-dzisiejszego-zachowania
- **Potrzebuje:** nic
- **PRD refs:** US-01, US-02, FR-001, FR-002, FR-003, FR-004; scenariusz pierwszej wersji, kroki 1–6; `[preserved]`: godziny, menu, „Zamów na wynos”, `/zdrowie`, `/zamow`, publikacja z `main` po testach, podgląd z adresem zamówień do testów, zatwierdzanie przez właściciela; `[new]`: opis uruchomienia w `README.md`, testy dzisiejszego zachowania, skrypt testów i jego zależności; `## Constraints & Compatibility`: żaden plik strony, Workera ani workflow nie zmienia się.
- **Prerequisites:** —
- **Parallel with:** —
- **Blockers:** —
- **Unknowns:**
  - Czy adresy zamówień (produkcja i podgląd, oba `.example.com`) są prawdziwe? Zostają, jak są; wpis D-001 w `context/foundation/limitations.md`. — Owner: user. Block: no.
  - Czy strona jest dziś opublikowana i czy sekrety publikacji są ustawione w repozytorium? Sprawdza posiedzenie dostępów przed pierwszą publikacją, nie ten kawałek. — Owner: user. Block: no.
- **Risk:** Pierwszy kawałek, bo każdy następny przechodzi przez testy, które chronią to, co działa dziś; ryzyko: test, który zmieni dzisiejsze zachowanie (kawałek nie rusza plików strony ani Workera), oraz testy w przeglądarce, które wymagają programu kontenerów na komputerze Factory (polecenie administratora z `## Do decyzji na posiedzeniu` w `context/foundation/start.md`, wklejane przez Maestro przed pierwszym kawałkiem). Kawałek kończy się wraz z PRD: nie ma po nim następnego stanu, na który trzeba czekać.
- **Status:** ready

Zakres kawałka (fazy według PRD refs, w kolejności budowy):

1. **README i polecenie sprawdzające.** `README.md` dostaje sekcję z opisem uruchomienia projektu i jego testów (dopisane linie, bez zmiany istniejących). Skrypt testów i zależności (Chromium sterowany z kodu) dochodzą razem z plikiem blokady, więc polecenie z `## Verify` w `CLAUDE.md` zmienia się na `npm ci && npm test`; dotychczasowy `node --test` z 3 testami dalej przechodzi, a trasa `/zamow` dostaje test na poziomie Workera (status 302 i nagłówek `location` z ustawienia).
2. **US-01 (kroki 1–4 i 6).** Test w Chromium w 1280×800 i 390×844: nazwa i hasło „Kawa, ciasta i śniadania przy rynku”, godziny (pon.–pt. 7:00–19:00, sob.–niedz. 9:00–20:00), cztery pozycje menu z cenami (espresso 9 zł, cappuccino 13 zł, sernik z rabarbarem 16 zł, jajecznica na maśle 22 zł), link „Zamów na wynos” widoczny i klikalny, `/zdrowie` pokazuje samo „ok”; w obu rozdzielczościach bez przewijania w poziomie.
3. **US-02 (krok 5, ścieżka na żywo `zamowienie`).** Ten kawałek dostarcza całą ścieżkę do stanu końcowego (polecenie sprawdzenia ścieżki przechodzi ją w całości): aplikacja testowa (lokalny podgląd Workera z ustawieniem adresu zamówień), w Chromium w obu rozdzielczościach klik „Zamów na wynos”, przechwycone przekierowanie 302 porównane z adresem z ustawienia (produkcja i podgląd); do usługi zamówień nie idą żadne dane, jedno zapytanie bez danych tylko informuje, czy usługa odpowiada (brak odpowiedzi to znana luka D-001, nie błąd kroku). Wynik sprawdzenia podaje, czy usługa pod adresem odpowiada.
4. **Zatwierdzanie (FR-004).** Zmiany tego kawałka idą gałęzią i pull requestem do zatwierdzenia przez właściciela; kawałek nie zmienia workflow ani ochrony gałęzi `main`.

## Done

(Empty on first generation; `/archive` appends entries.)
