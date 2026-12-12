---
project: Kawiarnia Pod Lipą
context_type: brownfield
incumbent: null
product_type: web-app
target_scale:
  users: medium
  qps: niski, strona wizytówka
  data_volume: kilka plików statycznych, bez bazy danych
created: 2026-12-12
updated: 2026-12-12
checkpoint:
  current_phase: 8
  phases_completed: [1, 2, 3, 4, 5, 6, 7]
  gray_areas_resolved:
    - topic: tryb przejęcia
      decision: "przejęcie istniejącego projektu, bez pytań do człowieka; rozstrzygnął: agent (technika)"
    - topic: target_scale.users
      decision: "medium (do 100 jednoczesnych gości), bo to strona jednej lokalnej kawiarni; rozstrzygnął: agent (technika)"
    - topic: runda sokratejska (Step 4.5)
      decision: "pominięta: przejęcie nie niesie zmiany, więc nie ma czego podważać"
  frs_drafted: 4
  quality_check_status: warned
---

# Notatki kształtowania: Kawiarnia Pod Lipą

Źródło: `## Opis właściciela` w `context/foundation/start.md` (link do repozytorium i słowa człowieka) oraz kod w tym folderze. Przejęcie nie ma rundy sokratejskiej, bo nie niesie zmiany.

## Current System

Strona jednej kawiarni, działająca na Cloudflare Workers. Strona (`strona/index.html`, `strona/styl.css`) pokazuje nazwę i hasło „Kawa, ciasta i śniadania przy rynku”, godziny otwarcia (pon.–pt. 7:00–19:00, sob.–niedz. 9:00–20:00), menu z czterema pozycjami i cenami (espresso 9 zł, cappuccino 13 zł, sernik z rabarbarem 16 zł, jajecznica na maśle 22 zł) oraz link „Zamów na wynos”.

Worker (`src/index.js`) robi trzy rzeczy: odpowiada `ok` pod `/zdrowie`, przekierowuje `/zamow` (302) pod zewnętrzny adres zamówień z ustawienia `ADRES_ZAMOWIEN`, a resztę oddaje ze strony statycznej. Samej obsługi zamówień w tym repo nie ma: należy do osobnej usługi pod innym adresem.

Publikacja: każde wysłanie na `main` uruchamia testy (`npm test`) i wdraża stronę (`.github/workflows/start.yml`). Każda inna gałąź dostaje własny podgląd z adresem zamówień do testów (`.github/workflows/podglad.yml`). Testy (`test/strona.test.js`) sprawdzają godziny, menu i punkt zdrowia; osobny workflow `testy.yml` uruchamia je na pull requestach i na `main`.

Użytkownicy: goście kawiarni, którzy sprawdzają godziny i menu oraz przechodzą do zamówienia na wynos. Właściciel kawiarni jest właścicielem repozytorium.

## Vision & Problem Statement

Właściciel chce, żeby jego działająca strona kawiarni była dalej rozwijana. Konkretnej zmiany w słowach nie podał, więc przejęcie niczego nie zmienia w zachowaniu strony; kolejne zmiany idą po przejęciu zwykłą drogą zmiany.

## User & Persona

Główna persona: gość kawiarni na telefonie albo komputerze, który chce szybko sprawdzić godziny i menu albo zamówić na wynos. Druga strona: właściciel, który zatwierdza zmiany, zanim zobaczą je goście.

## Success Criteria

### Primary

1. Strona działa po przejęciu tak samo jak dziś: godziny, menu i link „Zamów na wynos” są na miejscu.
2. Żadna zmiana nie trafia do gości bez zatwierdzenia przez właściciela.

### Secondary

Brak: człowiek nie podał żadnego dodatkowego celu.

### Guardrails

- `/zdrowie` dalej odpowiada `ok`.
- `/zamow` dalej przekierowuje pod adres zamówień; podgląd gałęzi używa adresu do testów, a nie prawdziwego.
- Publikacja z `main` dalej wdraża stronę po przejściu testów.

## Functional Requirements

- FR-001: Gość może zobaczyć godziny otwarcia kawiarni. Priority: must-have. Change: preserved
- FR-002: Gość może zobaczyć menu z cenami. Priority: must-have. Change: preserved
- FR-003: Gość może przejść z linku „Zamów na wynos” do usługi zamówień. Priority: must-have. Change: preserved
- FR-004: Właściciel może zatwierdzić każdą zmianę, zanim trafi do gości. Priority: must-have. Change: preserved

## User Stories

### US-01: Gość sprawdza godziny i menu

- **Given** gość otwiera stronę kawiarni
- **When** strona się załaduje
- **Then** widzi godziny otwarcia i menu z cenami oraz link „Zamów na wynos”

### US-02: Gość zamawia na wynos

- **Given** gość jest na stronie głównej
- **When** klika „Zamów na wynos”
- **Then** trafia pod adres usługi zamówień

## Non-Functional Requirements

- Strona ładuje się dla gościa bez logowania i bez dodatkowych kroków (z kodu: zwykłe pliki statyczne).
- Punkt zdrowia `/zdrowie` odpowiada w tej samej sekundzie co strona (próg dokładny do ustalenia: luka 3).
- Żadne dane gości nie są zbierane przez tę stronę (z kodu: brak formularzy i bazy).

## Business Logic

No domain logic change.

Jedyna reguła to przekierowanie `/zamow` pod adres z ustawienia, innego na produkcji i w podglądzie.

## Access Control

Strona jest publiczna, bez logowania i bez ról. Zmiany w repozytorium może zatwierdzać tylko właściciel (jego słowa: „Każdą zmianę chcę zobaczyć i zatwierdzić, zanim trafi do gości”).

## Constraints & Preserved Behavior

- Zostaje: godziny, menu, `/zdrowie`, `/zamow`, układ pliku `strona/` i Worker w `src/index.js`.
- Zostaje: wdrożenie z `main` po testach i podgląd każdej innej gałęzi z adresem zamówień do testów.
- Zostaje: adres zamówień na produkcji (`https://zamowienia.kawiarnia-pod-lipa.example.com`) i w podglądzie (`https://zamowienia-podglad.kawiarnia-pod-lipa.example.com`); oba wyglądają na adresy przykładowe (`.example.com`).
- Integracje: Cloudflare Workers (wdrożenie kluczami w sekretach GitHuba `CLOUDFLARE_API_TOKEN` i `CLOUDFLARE_ACCOUNT_ID`), usługa zamówień pod osobnym adresem.
- Zatwierdzanie: właściciel zatwierdza każdą zmianę przed publikacją (słowa człowieka).

## Non-Goals

- Zmiana wyglądu, treści albo menu: przejęcie niczego nie zmienia, a prośby o zmiany idą po przejęciu.
- Własna obsługa zamówień w tym repo: zamówienia są w osobnej usłudze.
- Przenoszenie strony na inny hosting: strona zostaje na Cloudflare Workers.

## Forward: tech-stack

Brak wskazań człowieka. Stan z kodu: Cloudflare Workers, JavaScript (moduły ES), testy `node --test`, Node 22 w workflow.

## Forward: technical-roadmap

Brak wskazań człowieka.

## Quality cross-check

1. **Luka: słowa człowieka nie podają konkretnej zmiany** („rozwijaj ją dalej”). Skutek: przejęcie nie ma celu rozwoju; kierunek ustali Maestro z człowiekiem po przejęciu zwykłą drogą zmiany.
2. **Luka: adresy zamówień wyglądają na przykładowe (`.example.com`).** Skutek: nie wiadomo z kodu, czy „Zamów na wynos” działa dla prawdziwych gości; trzeba to potwierdzić z właścicielem.
3. **Luka: brak liczb o ruchu i czasie odpowiedzi.** Skutek: `target_scale` i próg odpowiedzi są oszacowane z rodzaju strony, a nie zmierzone.
4. **Luka: nie wiadomo, czy sekrety Cloudflare są ustawione w repozytorium i czy strona jest dziś wdrożona.** Skutek: posiedzenie dostępów musi to sprawdzić przed wdrożeniem.
