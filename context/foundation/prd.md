---
project: Kawiarnia Pod Lipą
version: 1
status: draft
created: 2026-12-12
context_type: brownfield
product_type: web-app
target_scale:
  users: medium
  qps: niski, strona wizytówka
  data_volume: kilka plików statycznych, bez bazy danych
---

# PRD: Kawiarnia Pod Lipą

## Current System Overview

See context/foundation/shape-notes.md, section ## Current System.

## Problem Statement & Motivation

See context/foundation/shape-notes.md, section ## Vision & Problem Statement.

## User & Persona

See context/foundation/shape-notes.md, section ## User & Persona.

## Success Criteria

See context/foundation/shape-notes.md, section ## Success Criteria.

### Scenariusz pierwszej wersji

Przejęcie niczego nie zmienia, więc scenariusz opisuje to, co strona robi dziś i co Factory sprawdza testami przed scaleniem każdego kawałka. Strona ma ekrany oglądane w przeglądarce, więc każdy krok jest sprawdzany w przeglądarce Chromium w dwóch rozdzielczościach: komputera 1280×800 i telefonu 390×844. W obu układ nie przewija się w poziomie, a elementy kroku są widoczne i klikalne. Każdy krok ma odpowiedź tak albo nie.

1. Gość otwiera stronę główną i widzi nazwę „Kawiarnia Pod Lipą” oraz hasło „Kawa, ciasta i śniadania przy rynku”.
   Sprawdzenie: test w przeglądarce Chromium w rozdzielczościach 1280×800 i 390×844; nagłówek i hasło są widoczne, bez przewijania w poziomie.
2. Gość widzi godziny otwarcia: poniedziałek–piątek 7:00–19:00, sobota–niedziela 9:00–20:00.
   Sprawdzenie: test w przeglądarce Chromium w rozdzielczościach 1280×800 i 390×844; sekcja godzin jest widoczna z obiema liniami, bez przewijania w poziomie.
3. Gość widzi menu z czterema pozycjami i cenami: espresso 9 zł, cappuccino 13 zł, sernik z rabarbarem 16 zł, jajecznica na maśle 22 zł.
   Sprawdzenie: test w przeglądarce Chromium w rozdzielczościach 1280×800 i 390×844; wszystkie cztery pozycje z cenami są widoczne, bez przewijania w poziomie.
4. Gość widzi link „Zamów na wynos” i może go kliknąć.
   Sprawdzenie: test w przeglądarce Chromium w rozdzielczościach 1280×800 i 390×844; link jest widoczny i klikalny, bez przewijania w poziomie.
5. Gość klika „Zamów na wynos” i zostaje przekierowany pod adres usługi zamówień; na stronie opublikowanej jest to adres prawdziwy, a w podglądzie gałęzi adres do testów.
   Sprawdzenie: test w przeglądarce Chromium w rozdzielczościach 1280×800 i 390×844; test klika link, przechwytuje przekierowanie i porównuje adres docelowy z adresem ustawionym dla produkcji i dla podglądu, bez wchodzenia na samą usługę zamówień.
   Na żywo: ścieżka zamowienie; test na atrapie sprawdza, że kliknięcie przekierowuje pod ustawiony adres zamówień, bez udziału prawdziwej usługi zamówień.
6. Strona odpowiada na adres `/zdrowie` tekstem „ok”.
   Sprawdzenie: test w przeglądarce Chromium w rozdzielczościach 1280×800 i 390×844; adres `/zdrowie` pokazuje samo „ok”, bez przewijania w poziomie.

## User Stories

See context/foundation/shape-notes.md, section ## User Stories.

## Scope of Change

See context/foundation/shape-notes.md, section ## Functional Requirements (pozycje „Change: preserved”).

- [preserved] FR-001: godziny otwarcia widoczne dla gościa, jak dziś.
- [preserved] FR-002: menu z cenami widoczne dla gościa, jak dziś.
- [preserved] FR-003: „Zamów na wynos” prowadzi do usługi zamówień, jak dziś.
- [preserved] FR-004: właściciel zatwierdza każdą zmianę, zanim trafi do gości.
- [preserved] Punkt zdrowia `/zdrowie`, przekierowanie `/zamow`, publikacja z głównej gałęzi po testach i podgląd każdej innej gałęzi z adresem zamówień do testów.
- [new] Opis uruchomienia projektu w README.md.
- [new] Testy dzisiejszego zachowania aplikacji.
- [new] Skrypt testów i jego zależności.
- [new] Pliki Factory: .factory-projekt, context/, mise.toml, .claude/ oraz linie dopisane na końcu CLAUDE.md i .gitignore.

## Constraints & Compatibility

Przejęcie nie może zepsuć dzisiejszego zachowania strony:

- Godziny otwarcia, menu z cenami, układ plików strony i dotychczasowy kod obsługujący stronę zostają bez zmian; Factory nie zmienia, nie usuwa i nie przenosi żadnego pliku projektu.
- `/zdrowie` dalej odpowiada „ok”, a `/zamow` dalej przekierowuje pod adres zamówień.
- Adres zamówień na produkcji i w podglądzie zostają takie, jakie są dziś; podgląd gałęzi dalej używa adresu do testów, a nie prawdziwego.
- Publikacja z głównej gałęzi dalej wdraża stronę po przejściu testów, a każda inna gałąź dalej dostaje własny podgląd; istniejące sposoby publikacji i uruchamiania testów zostają.
- Dostępy do publikacji zostają tam, gdzie są dziś; Factory ich nie zmienia i nie zapisuje w repozytorium.
- Żadna zmiana nie trafia do gości bez zatwierdzenia przez właściciela.
- Strona dalej nie zbiera danych gości.

Factory dokłada do repozytorium przejętego projektu bez pytania, i tylko to (nic poza context/, mise.toml i .claude/ nie dostaje nowych plików):

- opis uruchomienia projektu w README.md;
- testy dzisiejszego zachowania aplikacji;
- skrypt testów i jego zależności;
- pliki Factory: .factory-projekt, context/, mise.toml, .claude/ oraz linie dopisane na końcu CLAUDE.md i .gitignore (te dwa pliki dostają wyłącznie dopisane linie).

## Business Logic Changes

No domain logic change.

See context/foundation/shape-notes.md, section ## Business Logic (jedyna reguła: `/zamow` prowadzi pod adres zamówień, inny na produkcji i w podglądzie).

## Access Control Changes

No access control changes — current model preserved. See context/foundation/shape-notes.md, section ## Access Control.

## Non-Goals

- Zmiana wyglądu, treści albo menu: przejęcie niczego nie zmienia, a prośby o zmiany idą po przejęciu zwykłą drogą zmiany.
- Własna obsługa zamówień w tej stronie: zamówienia należą do osobnej usługi pod innym adresem.
- Przenoszenie strony w inne miejsce publikacji: strona zostaje tam, gdzie działa dziś.
- Zmiana zachowania, które sprawdzają testy Factory: godziny, menu, `/zdrowie` i `/zamow` zostają takie jak dziś.

## Open Questions

Notatki kształtowania nie niosą zmiany, więc żadne z poniższych pytań nie blokuje przejęcia. Wszystkie pochodzą z `## Quality cross-check` w context/foundation/shape-notes.md.

1. **Jaką pierwszą zmianę chcesz na stronie?** — TBD by user, po przejęciu. Block: no.
   - Opis: napisałeś „rozwijaj ją dalej”, ale nie podałeś konkretnej zmiany (np. nowej pozycji w menu albo innych godzin). Przejęcie niczego nie zmienia, więc po nim strona wygląda dokładnie jak dziś.
   - Rekomendacja: zgłosić pierwszą zmianę po przejęciu zwykłą drogą zmiany.
   - Pytanie: Jaką pierwszą zmianę chcesz na stronie? Odpowiedz: „Pierwsza zmiana: <co ma się zmienić>”.
2. **Czy adresy zamówień są prawdziwe?** — TBD by user. Block: no (nie zmienia przejęcia, ale decyduje, czy goście naprawdę zamówią).
   - Opis: oba adresy usługi zamówień (na stronie opublikowanej i w podglądzie) wyglądają na przykładowe, więc nie wiadomo, czy goście po kliknięciu „Zamów na wynos” trafiają do działającego zamówienia.
   - Rekomendacja: potwierdzić z właścicielem prawdziwy adres i zmienić go zwykłą zmianą po przejęciu.
   - Pytanie: Czy „Zamów na wynos” ma dziś prowadzić pod prawdziwy adres? Odpowiedz: „Prawdziwy adres zamówień to <adres>” albo „Adres jest prawidłowy, zostaw”.
3. **Jaki jest dzisiejszy ruch i czas odpowiedzi strony?** — TBD by user. Block: no.
   - Opis: nie ma liczb o ruchu ani o czasie odpowiedzi, więc skalę „do 100 gości jednocześnie” i próg „odpowiedź w tej samej sekundzie” oszacowano z rodzaju strony, a nie zmierzono.
   - Rekomendacja: zostawić oszacowanie; wrócić do niego, gdy pojawi się prawdziwy ruch.
   - Pytanie: Czy to oszacowanie wystarcza? Odpowiedz: „Zostaw oszacowanie” albo „Dziennie wchodzi na stronę około <liczba> osób”.
4. **Czy strona jest dziś opublikowana i czy dostępy do publikacji są ustawione?** — TBD by user. Block: no (sprawdza posiedzenie dostępów przed wdrożeniem).
   - Opis: z samego kodu nie widać, czy dostępy do publikacji są ustawione w repozytorium i czy goście widzą dziś działającą stronę. Bez nich pierwsza zmiana po przejęciu może nie trafić do gości.
   - Rekomendacja: sprawdzić to przed pierwszą publikacją, na posiedzeniu dostępów.
   - Pytanie: Czy strona jest dziś opublikowana? Odpowiedz: „Tak, strona działa pod adresem <adres>” albo „Nie, jeszcze nie była publikowana”.
