# Wersje systemu

Ta strona mówi, co znaczy numer wydania naszego systemu i kiedy przyjdzie wersja 1.0. Chodzi o wersję **naszego** projektu, nie gry: numer patcha LOTRO opisuje strona [Wersja gry — GameVersion](Wersja-gry-‐-GameVersion).

## Numer wydania

Każde wydanie ma numer w formie `vX.Y.Z`, na przykład `v0.1.0`.

- **Y** (środkowa liczba) rośnie, kiedy dochodzi coś, co zauważy tłumacz albo gracz.
- **Z** (ostatnia liczba) rośnie, kiedy wydanie zawiera tylko poprawki.
- **X** zmienia się raz: z 0 na 1, przy wydaniu dla graczy.

Nie każda zmiana dostaje numer. Każda zmiana i tak trafia na serwer. Numer to zakładka, która mówi: „to jest wydanie”. Numerów nie przypisujemy z góry do funkcji, bo kolejność prac się zmienia. Numer po prostu rośnie przy kolejnym wydaniu.

Aplikacja dla graczy ma własne numery w formie `desktop-vX.Y.Z` (pierwsza to `desktop-v0.1.0`), niezależne od wydań serwera `vX.Y.Z` (decyzja właściciela w [#45](https://github.com/koniecdev/LotroKoniecDev/issues/45), 16.11.2026).

## Teraz: wersje 0.x

0.x znaczy: system działa i jest używany, ale wciąż się zmienia.

Pierwsza oficjalna wersja to **0.1.0**. Wychodzi, kiedy praca tłumaczy trafia do codziennej kopii zapasowej. Od 11 listopada 2026 na stronie pracuje tłumacz spoza projektu, a jego pracy nie da się odtworzyć ręcznie.

## 1.0: wydanie dla graczy

Wersja 1.0 wychodzi, kiedy zwykły gracz może dostać polski tekst przez aplikację, bez wiersza poleceń. Muszą być prawdą wszystkie punkty poniżej (decyzja właściciela z 17.11.2026):

1. **Gracz instaluje jeden program, klika „Graj” i gra po polsku.** Nie instaluje .NET, nie uruchamia plików `.bat` i nie wpisuje adresu serwera.
2. **Edycja na stronie nie zabiera graczom polskiego tekstu.** Zapis tworzy propozycję, a gra dalej ma ostatni zatwierdzony tekst, dopóki nowa wersja nie zostanie zatwierdzona. Tłumaczyć może każde nowe konto, więc żadna edycja nie może sama zmienić tego, co widzi gracz.
3. **Aplikacja i instalator są podpisane.** Instalator nie prosi o uprawnienia administratora ([#1707](https://github.com/koniecdev/LotroKoniecDev/issues/1707)), więc przy instalacji nie ma okienka Windows z nazwą wydawcy. Wydawcę widać w ostrzeżeniu SmartScreen o pobranym pliku, kiedy Windows je pokazuje, i we właściwościach pliku. Bez podpisu w tych miejscach stoi „nieznany wydawca”. Podpis daje certyfikat Certum Open Source Code Signing (decyzja właściciela w [#1443](https://github.com/koniecdev/LotroKoniecDev/issues/1443), 6.12.2026). Wcześniej wybrany SignPath Foundation odpadł: jego warunki wykluczają projekt z zamkniętym składnikiem, a nasz zawiera bibliotekę gry `datexport.dll`. Certyfikat jest już kupiony. Od wersji 0.3.0 każde wydanie aplikacji jest podpisane, a wcześniejsze wyszły bez podpisu.
4. **Przed wydaniem jest przegląd bezpieczeństwa ścieżki gracza:** instalatora, samoaktualizacji aplikacji oraz pobierania i wgrywania pliku tłumaczenia.
5. **Polskie litery widać na każdym ekranie gry.** Dziś kilka miejsc, na przykład opisy na ekranie tworzenia postaci, używa czcionki bez polskich liter i pokazuje w ich miejscu „?”. Najpierw sprawdzamy, czy te miejsca mogą użyć innej czcionki z gry, która ma polskie litery. Litery dorysowujemy tylko tam, gdzie to nie pomoże (decyzja właściciela z 27.11.2026, [#1584](https://github.com/koniecdev/LotroKoniecDev/issues/1584); naprawa: [#1810](https://github.com/koniecdev/LotroKoniecDev/issues/1810)).
6. **Dowiadujemy się o błędach u graczy.** Kiedy aplikacja trafi na błąd, gracz może jednym kliknięciem wysłać nam raport. Po awarii aplikacja pyta o to przy następnym starcie. Bez kliknięcia nic nie wychodzi, chyba że gracz sam na to pozwolił. Przy pierwszym starcie aplikacja pyta o dwie osobne zgody: na automatyczne raporty i na statystyki użycia (ilu graczy ma którą wersję i jak często aplikacja się wywraca). Obie zgody można w każdej chwili cofnąć w ustawieniach. Raporty trafiają do serwisu Sentry na darmowym planie, z danymi w UE. Polityka prywatności opisuje, co aplikacja wysyła i komu (decyzja właściciela z 7.12.2026, [#1672](https://github.com/koniecdev/LotroKoniecDev/issues/1672), [#1673](https://github.com/koniecdev/LotroKoniecDev/issues/1673), [#1674](https://github.com/koniecdev/LotroKoniecDev/issues/1674), [#1675](https://github.com/koniecdev/LotroKoniecDev/issues/1675)).

Tickety, które do tego prowadzą, zbiera epic [#1346](https://github.com/koniecdev/LotroKoniecDev/issues/1346).

## Wersje 1.x: praca tłumaczy

Po 1.0 kolejne wydania 1.x dokładają to, co zabezpiecza i przyspiesza pracę tłumaczy. Te punkty były warunkami 1.0 do 17.11.2026, kiedy właściciel uznał, że aplikacja dla graczy nie może na nie czekać:

- **Aktualizacja gry niczego nie psuje** i nie wymaga od gracza ręcznej pracy.
- **Praca tłumaczy jest bezpieczna przed awarią i przed wandalem.** Jest codzienna kopia zapasowa, jedno konto nie zniszczy całego dorobku, a zmiany jednej osoby da się cofnąć bez cofania całej bazy.
- **Tekst zatwierdza ktoś inny niż jego autor.** Rolę Recenzent nadaje admin. Recenzent albo admin zatwierdza tłumaczenie albo odsyła je z powodem, a tłumacz ten powód widzi. Autor nigdy nie zatwierdza własnego tekstu, który nie był jeszcze w grze. Wyjątek: tekst, który już był w grze, jego autor może przywrócić z historii, a po zmianie angielskiego zatwierdzić ponownie bez drugiej osoby (decyzja właściciela z 13.11.2026, #1368). Konta prosto z rejestracji nie mają roli Recenzent, więc nawet kilka takich kont nie wypchnie niczego do gry.
- **Jest glosariusz.** To jedna lista ustalonych terminów, którą prowadzą recenzenci i admin. Zmiana hasła obowiązuje od razu i zostaje w historii. Edytor pokazuje termin i jego polską wersję, kiedy termin występuje w tłumaczonym tekście.
- **Powtarzalne teksty nie wymagają powtarzalnej pracy.** Teksty, które różnią się tylko liczbą, tłumaczy się raz, jednym wzorem dla całej grupy. Długie identyczne zdanie (od czterech słów) kopiuje się samo do pozostałych wierszy z tym samym tekstem. Krótki tekst (od jednego do trzech słów) nie kopiuje się sam, bo to samo krótkie słowo znaczy w różnych miejscach co innego. Tłumacz widzi pozostałe wiersze z tym samym tekstem i sam decyduje, czy skopiować tłumaczenie do wszystkich, czy tylko do wybranych (decyzja właściciela z 27.11.2026). Grupa i jej kopie przechodzą jednym akceptem. Pierwszy krok przychodzi wcześniej, jeszcze w 0.x: edytor ma przycisk, który zapisuje ten sam tekst we wszystkich wierszach bez zatwierdzonego tłumaczenia z identycznym angielskim, przy tekście każdej długości. To puste wiersze i wersje robocze, niezależnie od tego, kto je wpisał (decyzja właściciela z 5.12.2026). Wiersze zatwierdzone, także te z czekającą poprawką, i wiersze „Do ponownego sprawdzenia” zostają bez zmian, a każda kopia czeka na akcept jak zwykły zapis (decyzja właściciela z 27.11.2026). Zastąpiona wersja robocza zostaje w historii propozycji, a w dziennym limicie tłumacza taka kopia liczy się jak każdy zapis w wierszu, który ma już polski tekst (decyzja właściciela z 5.12.2026).
- **Admin może wgrać szkice tłumaczeń z AI.** Szkic ma w historii oznaczenie AI i czeka na akcept recenzenta. Sam nigdy nie trafia do gry graczy i nie zastępuje tekstu, który napisał człowiek. Szkice robi narzędzie z repozytorium projektu: wybiera teksty, podaje modelowi kontekst i glosariusz, a placeholdery i znaczniki sprawdza, zanim szkic trafi do pliku.
- **Recenzent może sprawdzić szkice w grze.** Recenzent i admin pobierają ze strony plik testowy: wszystkie zatwierdzone teksty i wszystkie czekające propozycje, także szkice AI. Otwierają go w aplikacji, która wgrywa go do ich zwykłej gry, bez drugiej instalacji LOTRO. Kiedy wrócą do pliku graczy, mają na tej samej instalacji dokładnie to, co gracze. Gracze nigdy nie dostają pliku testowego (decyzja właściciela z 23.11.2026, [#1531](https://github.com/koniecdev/LotroKoniecDev/issues/1531); przez aplikację, nie wiersz poleceń, od 21.12.2026).
- **Zatwierdzony tekst może dostać uwagę „do sprawdzenia”.** Tekst zostaje zatwierdzony i dalej jest w grze. Uwagę z powodem dodaje recenzent albo admin, a admin może też wgrać uwagi z AI. Jeden wiersz może mieć kilka uwag. Każdy widzi je w edytorze i może nimi przefiltrować listę. Uwagi znikają, kiedy recenzent albo admin zatwierdzi nową wersję wiersza albo uzna, że tekst zostaje bez zmian. AI nigdy samo nie zmienia tekstu, który napisał albo zatwierdził człowiek (decyzja właściciela z 23.11.2026, [#1529](https://github.com/koniecdev/LotroKoniecDev/issues/1529), [#1530](https://github.com/koniecdev/LotroKoniecDev/issues/1530)).
- **Wiemy, co znaczą znaczniki gramatyczne** na końcu nazw w tekstach gry (na przykład `[m]` albo `[p]`) i jak gra skleja nazwy z kilku części. Tłumacz ma jasną regułę, co z nimi robić.
- **Jest przegląd bezpieczeństwa** wszystkich pozostałych ścieżek w systemie.
- **Wiersze, w których nie ma nic do tłumaczenia, nie udają pracy.** Puste teksty, same kropki i notatki twórców gry (na przykład `DNT`) mają własny status. Nie ma ich na liście tłumaczy i nie zaniżają postępu. Admin może taki status nadać albo zdjąć ręcznie.

Każde takie wydanie podnosi środkową liczbę, w kolejności, w jakiej funkcje są gotowe.

Tickety zbiera epic [#1455](https://github.com/koniecdev/LotroKoniecDev/issues/1455).

## Po wersjach 1.x: dopracowana aplikacja

Kolejność prac: najpierw aplikacja potrzebna do 1.0, potem dopracowany system tłumaczy (1.x), a dopiero potem dopracowana aplikacja. Ten etap nie ma terminu (decyzja właściciela z 21.12.2026):

- **Nie ma narzędzia wiersza poleceń.** Eksport tekstów z gry też robi aplikacja. To jeden program mniej do utrzymania i jedna droga ataku mniej. Pierwszy krok, bez pośpiechu: narzędzie przestaje wgrywać tłumaczenie i uruchamiać grę ([#1784](https://github.com/koniecdev/LotroKoniecDev/issues/1784)).
- **Aplikacja nie ma logowania.** To dużo pracy i nowe miejsca na atak i awarię, a zysk jest mały. Plik ze strony, na przykład plik recenzenta, przeglądarka otwiera w aplikacji przez jej własny typ pliku.

## Niezależnie od 1.0

- **Katalog treści gry** (questy, przedmioty i reszta danych z LOTRO Companion) nie jest warunkiem wydania 1.0. Powstaje już teraz i wchodzi do systemu, kiedy będzie gotowy, także przed 1.0 (decyzja właściciela z 16.11.2026). Katalog nigdy nie zmienia tłumaczeń ani pliku, który pobiera gracz, więc gracz nic bez niego nie traci. Przyspiesza za to pracę tłumaczy.

## Po 1.0

- Wszystko, co w backlogu ma etykietę `post-mvp`, przychodzi po 1.0.

## Powiązane artykuły

- **[Wersja gry — GameVersion](Wersja-gry-‐-GameVersion)**: numer patcha gry, czyli zupełnie inny numer niż ten na tej stronie.
