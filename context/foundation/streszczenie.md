# Streszczenie: przejęcie strony Kawiarni Pod Lipą

## Jak to działa na przykładzie

Pani Ola siedzi w tramwaju z telefonem i chce wiedzieć, czy zdąży na śniadanie. Otwiera stronę kawiarni i od razu widzi nazwę „Kawiarnia Pod Lipą” i hasło „Kawa, ciasta i śniadania przy rynku”. Niżej są godziny otwarcia: w tygodniu 7:00–19:00, w weekend 9:00–20:00. Dalej menu z czterema pozycjami: espresso 9 zł, cappuccino 13 zł, sernik z rabarbarem 16 zł, jajecznica na maśle 22 zł. Nic nie trzeba przewijać na boki ani się logować. Ola dotyka „Zamów na wynos” i po chwili trafia pod adres usługi zamówień, a strona kawiarni nie zapisuje o niej żadnych danych. Na komputerze w domu wygląda to tak samo. Po przejęciu strona wygląda i działa dokładnie jak dziś: zmieni się tylko to, że przed każdą zmianą Factory sprawdzi te kroki na komputerowym i telefonicznym ekranie, a Ty zobaczysz i zatwierdzisz każdą zmianę, zanim zobaczą ją goście.

## Pod spodem

Strona działa dziś w publicznej usłudze, w której kawiarnia ma konto: każda zatwierdzona zmiana jest tam publikowana automatycznie po przejściu testów, a każda inna wersja dostaje własny podgląd. Strona to kilka zwykłych plików bez bazy danych; zamówienia obsługuje osobna usługa pod własnym adresem.

Co Factory dopisze do Twojego projektu:

- opis uruchomienia projektu (plik z opisem): dzięki niemu każdy, także Ty, wie, jak uruchomić stronę i jej testy;
- testy dzisiejszego zachowania strony: każda zmiana najpierw przejdzie sprawdzenie, że godziny, menu, „Zamów na wynos” i adres sprawdzający działanie strony zostały takie jak dziś;
- skrypt do uruchamiania tych testów i jego zależności: potrzebny do sprawdzania strony w przeglądarce na komputerze i telefonie;
- pliki Factory (znacznik projektu, folder z opisem pracy, plik z wersją środowiska i ustawienia pomocnicze) oraz kilka linii dopisanych na końcu dwóch istniejących plików pomocniczych; żadna z tych linii nie zmienia wyglądu ani działania strony.

Czego Factory nie zrobi:

- zatwierdzanie: nie do przystosowania: główna gałąź projektu wymaga zatwierdzenia zmian przez inną osobę · po co: żeby żadna zmiana nie trafiła do gości bez zgody · skutek: Factory nie wyśle zmiany na tę gałąź sama, tylko przygotuje ją do Twojego zatwierdzenia · dostęp: nie trzeba

Na komputerze, na którym Factory buduje, po Twojej akceptacji Factory zainstaluje bez uprawnień administratora środowisko do uruchamiania strony i testów w wersji, której używa dziś publikacja, oraz przeglądarkę do testów razem z jej narzędziem (pobiera je pierwszy kawałek). Do uruchamiania testów w przeglądarce w zamkniętym pudełku, do zapory i do prywatnego podglądu potrzebne będą polecenia administratora, które wkleisz przez Maestro (szczegóły niżej w części o komputerze). Zależności projektu Factory zainstaluje z pliku blokady, który doda razem ze skryptem testów (dziś projekt nie ma zależności).

## Ograniczenia

- Strona jest publiczna i bez logowania: nie ma kont gości ani ról, więc żaden gość nie ma osobnego widoku ani zapisanych danych.
- Każdą zmianę zatwierdzasz Ty, zanim trafi do gości: przez to odpada możliwość, że zmianę opublikuje ktoś inny albo Factory sama.
- Automatyczne sprawdzenia biegną w jednej, najpopularniejszej przeglądarce i w dwóch rozmiarach ekranu (komputer i telefon): odpadają osoby z inną przeglądarką albo z tabletem, których układ Factory nie sprawdzi samodzielnie.
- Zamówienia na wynos obsługuje osobna usługa pod innym adresem: strona sama niczego nie przyjmuje, więc gość bez działającej usługi zamówień niczego nie zamówi.
- Przejęcie niczego nie zmienia w treści strony: godziny, menu i wygląd zostają takie jak dziś, więc nikt nie dostanie nowych funkcji, dopóki nie zgłosisz pierwszej zmiany.

## Czego nie wiemy

- Decyzje bez podstawy: brak.
- Pierwsza zmiana: napisałeś „rozwijaj ją dalej”, ale nie podałeś konkretnej zmiany, więc po przejęciu strona wygląda jak dziś; pierwszą zmianę zgłosisz zwykłą drogą po przejęciu.
- Adresy zamówień: oba adresy usługi zamówień (dla gości i dla podglądu) wyglądają na przykładowe, więc nie wiemy, czy „Zamów na wynos” prowadzi gości do działającego zamówienia; zostają takie jak dziś, a sprawa jest zapisana w rejestrze ograniczeń.
- Ruch na stronie: nie ma liczb o dzisiejszym ruchu ani o czasie odpowiedzi; przyjęliśmy do 100 gości naraz z rodzaju strony, a nie z pomiaru.
- Publikacja: z samego kodu nie widać, czy dostępy do publikacji są ustawione i czy goście widzą dziś działającą stronę; sprawdzi to posiedzenie dostępów przed pierwszą publikacją.
- Rozstrzygnięte przez nas bez pytania (technika): opis aplikacji dotyczy tylko dzisiejszego zachowania; „Zamów na wynos” sprawdzamy też na żywo; podgląd z adresem do testów nie ma osobnego kroku; wersja środowiska to ta, na której strona jest dziś publikowana; brak typów w kodzie nie zatrzymuje przejęcia, bo wyrównują go dodatkowe zasady i testy każdej nowej trasy; wszystkie 6 kroków sprawdzamy na obu ekranach; brak programu do pudełek na testy rozwiązuje jedno polecenie administratora.
- Sprawdzenie na żywo: ścieżka „zamowienie” (krok „Zamów na wynos”): Factory uruchomi działającą wersję testową, kliknie link na ekranie komputera i telefonu i sprawdzi, że przekierowanie prowadzi pod ustawiony adres zamówień; do usługi zamówień nie trafiają żadne dane gościa ani Twoje (przeglądarka testowa dostaje tylko adres przekierowania, a jedno zapytanie bez danych pod ten adres tylko sprawdza, czy usługa odpowiada). Nie trzeba żadnego dostępu ani klucza. Szacunek kosztu sprawdzeń całej roadmapy: 0 zł, bo nie używamy płatnej usługi: jeden przebieg kosztuje 0 zł, a razy liczba ścieżek (1), razy 2 (przed scaleniem i po publikacji), razy 3 próby, razy górna granica liczby kawałków dotykających tego kroku (kilka) to nadal 0 zł; ta sama górna granica 0 zł dotyczy sprawdzeń kroków kluczowych przy każdej publikacji.
- Kroki, których Factory nie sprawdzi sama: brak.

## Koszt

- Strona dalej działa w usłudze, w której kawiarnia ma konto dziś: Factory niczego tu nie dokupuje. Nie znamy planu ani rachunku tego konta, więc nie podajemy kwoty; przy najgorszym przypadku (płatny plan) to kilka dolarów miesięcznie, ale to założenie, nie sprawdzony fakt. Dodatkowych usług Factory nie dokupuje.
- Prywatny podgląd (jeśli go przyjmiesz) działa na darmowym planie usługi do prywatnej sieci: 0 zł miesięcznie.
- Dodatkowy koszt testów: czas testów w pudełku na serwerze Factory przed scaleniem każdego kawałka (szacunek, najgorszy przypadek: do kilku minut na kawałek, a jednorazowe pobranie ok. 2 GB przy pierwszym kawałku) i przez to dłuższy krok budowy kawałka. Nie dolicza się minut automatycznych sprawdzeń na platformie z kodem, bo ten projekt ma je już dziś i Factory ich nie zmienia ani nie dokłada.

## Dodatek: technologia

Technologia zostaje Twoja:

- język: JavaScript (moduły ES), środowisko Node 22 (wersja z automatycznych sprawdzeń projektu);
- aplikacja: pojedynczy Worker na Cloudflare Workers (`src/index.js`, ustawienia w `wrangler.toml`) i statyczna strona HTML i CSS w `strona/`; bez bazy, bez kroku budowania i bez zależności;
- testy: wbudowane `node --test` uruchamiane poleceniem `npm test`; testów w przeglądarce projekt dziś nie ma;
- publikacja: GitHub Actions: `start.yml` po wysłaniu na `main` (testy, potem wdrożenie przez wrangler 4), `podglad.yml` (podgląd innych gałęzi), `testy.yml` (testy na pull requestach);
- ocena stosu: werdykt `ready-with-compensation`; luki to brak typów i luźne konwencje tras (ręczne `if` w `src/index.js`), a wyrównują je dwa pliki zasad w `.claude/rules/` (`typy-workera.md`, `uklad-projektu.md`) oraz test każdej nowej trasy.

## Komputer, na którym Factory buduje

Wyniki sprawdzeń komputera (część „Wymagania komputera”):

- git, python3 i gitleaks: są (git 2.43.0, python3 3.12.3, gitleaks 8.30.1);
- mise 2026.11.4: jest, instaluje Node bez administratora; npm 11.20.0: jest;
- Node: na komputerze jest wersja 26.13.0, a projekt wymaga 22, której mise jeszcze nie ma; usługi pomocnicze, porty, pamięć (7935 MB) i dysk (wolne 64 GB) są w porządku;
- przeglądarka do testów: nie ma jej ani narzędzia do niej.

Po akceptacji:

- zainstaluję: node 22 (Node.js, JavaScript; nazwa z `[tools]` w `mise.toml`: node 22) (bez administratora); narzędzia szkieletu nie ma, bo to istniejący projekt; zależności projektu zainstaluję z jego pliku blokady (package-lock.json), który doda skrypt testów (dziś projekt nie ma zależności ani pliku blokady);
- testy w przeglądarce: Chromium sterowany z kodu (Playwright), obraz kontenera Playwright od Microsoftu (ok. 2 GB, rozmiar z pamięci, niesprawdzony w rejestrze), program kontenerów podman, którego nie ma; potrzebne jedno polecenie administratora, żeby testy strony biegły w zamkniętym pudełku: `apt-get update && apt-get install -y podman`;
- potrzebne jedno polecenie administratora na zaporę, bo dziś jej nie ma, a pomocnicza usługa budowanej aplikacji byłaby widoczna z internetu: `apt-get install -y ufw && ufw default deny incoming && ufw default allow outgoing && ufw allow "$(sshd -T | awk '/^port /{print $2; exit}')"/tcp && ufw --force enable` (samo bierze port SSH, a przy pustym wyniku kończy się błędem, zanim włączy zaporę);
- prywatny podgląd Tailscale: nie ma programu na komputerze; instalację i logowanie jako administrator poprowadzi posiedzenie dostępów (Possible access to your sensitive data: Twoje urządzenia byłyby w jednej sieci z komputerem Factory przez czas budowy, z regułą blokującą Factory połączenia do nich).
