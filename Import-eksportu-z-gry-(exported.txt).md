# Czym jest `exported.txt`

## Skrót

Nasze repozytorium zawiera dwie rzeczy:

- **TMS (Translation Management System)** — system, który tworzymy i testujemy: tu tłumaczymy i zatwierdzamy teksty.
- **Patcher** — osobny program na Windows. Potrafi odczytać pliki gry LOTRO, wyciągnąć z nich **wszystkie** teksty do jednego pliku tekstowego i później wgrać tłumaczenia z powrotem do gry.

Plik, który powstaje z takiego wyciągnięcia, nazywa się **`exported.txt`**.

## Po co istnieje eksport

`export` to jedna z funkcji Patchera. Wyciąga z prawdziwych plików gry wszystkie teksty, dokładnie tak, jak są tam zapisane.

SSG (firma utrzymująca LOTRO) trzyma teksty w swoich własnych archiwach binarnych — plikach `.dat`. Gra ma trzy takie pliki językowe: angielski, niemiecki i francuski.

Po eksporcie **jeden wiersz `exported.txt` = jeden tekst z pliku `.dat`**.

## Format wiersza

```
file_id||gossip_id||content||args_order||args_id||approved||source_digest
```

Kolumny rozdziela `||` (dwie pionowe kreski). W plikach CSV zwykle jest to przecinek — u nas `||`, bo przecinki występują w tekstach gry.

Przykład z prawdziwego eksportu:

```
620756992||6396484||Trying to repair items too quickly.. Please slow down with your requests.||NULL||NULL||1||3f9a1c0e7b2d4a55
620756992||169390724||<--DO_NOT_TOUCH!-->/<--DO_NOT_TOUCH!-->||1-2||1-2||1||9c02e4d1a7f0b366
```

## Kolumny 1 i 2 — `file_id` i `gossip_id` (klucz)

Razem tworzą identyfikator tekstu w grze (tzw. klucz kompozytowy). Tak właśnie LOTRO odnajduje konkretny tekst: prosi o parę `file_id` + `gossip_id` dla danego języka i wyświetla to, co dostanie. W przykładzie to `620756992||6396484`.

## Kolumna 3 — `content` (tekst)

Sam tekst z gry. Nazwa przedmiotu, opis questa, kwestia NPC — dosłownie każdy tekst, który widać w grze.

Fragment `<--DO_NOT_TOUCH!-->` to **placeholder na argument** — miejsce, w które gra sama wstawia zmienną, np. nazwę gracza. Tekst:

```
Let's go, <--DO_NOT_TOUCH!-->
```

w grze pojawi się jako `Let's go, Ariteku`. Placeholdera nie ruszamy — musi zostać dokładnie w tej formie.

## Kolumna 4 — `args_order` (kolejność argumentów)

W jednym tekście może być kilka placeholderów. Gra podstawia pod nie argumenty po kolei: pod pierwszy placeholder argument nr 1, pod drugi argument nr 2 itd.

Problem: w polskim zdaniu te argumenty czasem muszą stać w innej kolejności niż w angielskim.

Przykład — angielski tekst, gdzie argument 1 = nazwa gracza, argument 2 = nazwa przedmiotu:

```
<--DO_NOT_TOUCH!--> has received <--DO_NOT_TOUCH!-->
```

W grze: `Ariteku has received Narsil`. Po polsku chcemy `Narsil trafia do gracza Ariteku` — najpierw przedmiot (argument 2 - Narsil), potem gracz (argument 1 - Ariteku). Tłumacz pisze:

```
<--DO_NOT_TOUCH!--> trafia do gracza <--DO_NOT_TOUCH!-->
```

i w `args_order` wpisuje `2-1`. Czytamy to tak: *pierwszy placeholder w moim tekście to oryginalny argument nr 2, drugi to argument nr 1*. Patcher przy wgrywaniu tłumaczenia przestawia argumenty w pliku gry według tej listy.

| Wartość | Znaczenie |
|---|---|
| `NULL` | tekst nie ma placeholderów |
| `1-2` | dwa argumenty, kolejność bez zmian (tak zapisuje eksport) |
| `2-1` | dwa argumenty, zamienione miejscami |
| `1-3-2` | trzy argumenty, dwa ostatnie zamienione |

Zasady: liczba pozycji = liczba placeholderów w tekście, każdy numer dokładnie raz, numeracja od 1. Cokolwiek innego = wiersz odrzucony.

## Kolumna 5 — `args_id`

Ta kolumna **nic nie robi**. Eksport wpisuje tu to samo co w `args_order`, a program tylko sprawdza, czy format jest poprawny. Zostawiamy ją bez zmian i nigdy nie edytujemy. (Zaplanowana do usunięcia z formatu — ticket #739.)

## Kolumna 6 — `approved` (zatwierdzone)

Flaga: `1` = tłumaczenie zatwierdzone, wolno wgrać do gry; `0` = niezatwierdzone, Patcher pomija taki wiersz.

Eksport z gry zawsze daje `1` (to oryginalny angielski, nie ma czego zatwierdzać). W TMS tłumaczenie dostaje `1` dopiero po przejściu review.

## Kolumna 7 — `source_digest` (odcisk tekstu źródłowego)

16 znaków (cyfry i litery a–f), np. `3f9a1c0e7b2d4a55`. To skrót („hash”) angielskiego tekstu, z którego powstało tłumaczenie. Ten sam angielski tekst zawsze daje ten sam skrót; zmiana jednej litery daje zupełnie inny.

**Po co:** SSG co jakiś czas wydaje update gry i część angielskich tekstów się zmienia (np. quest dostaje nowy opis). Nasze polskie tłumaczenie jest wtedy nieaktualne — opisuje coś, czego już w grze nie ma.

**Jak działa:** przy wgrywaniu tłumaczeń Patcher dla każdego wiersza liczy skrót tekstu, który **teraz** siedzi w plikach gry, i porównuje go z `source_digest` z wiersza.

- Zgadza się → angielski się nie zmienił → polski tekst zostaje wgrany.
- Różni się → SSG zmieniło ten tekst → polski **nie** jest wgrywany, gracz widzi angielski. Lepszy aktualny angielski niż nieaktualny polski.

Tej kolumny nigdy nie edytujemy ręcznie — wylicza ją program.

## Dlaczego TMS nie czyta plików gry sam, tylko przez Patchera

Bo nie ma jak.

LOTRO to gra tylko na Windows. Żeby mieć na maszynie aktualne pliki `.dat`, trzeba odpalić launcher gry (wymaga DirectX), a sama gra waży kilkadziesiąt gigabajtów. W praktyce: potrzebny jest Windows z kartą graficzną.

TMS to aplikacja webowa. Działa w kontenerach — wyizolowanych, maksymalnie odchudzonych środowiskach linuksowych. Taki kontener fizycznie nie jest w stanie ani wyciągnąć tekstów z gry, ani wgrać ich z powrotem.

Stąd podział na trzy elementy:

| Element | Gdzie działa | Co robi |
|---|---|---|
| Klient LOTRO | Windows + DirectX | aktualizuje grę i dostarcza pliki `.dat` |
| Patcher | Windows | eksportuje surowe teksty z `.dat` (`exported.txt`) i wstrzykuje polskie teksty z powrotem do `.dat` |
| TMS | Linux, kontenery | tłumaczenie, review, zatwierdzanie; generuje `polish.txt` |

To poprawna architektura: program konsolowy na Windows bez problemu rozmawia z serwisem internetowym (API TMS). Obieg wygląda tak:

1. Patcher robi `export` → powstaje `exported.txt`.
2. Admin wgrywa `exported.txt` do TMS.
3. Tłumacze tłumaczą i zatwierdzają teksty w TMS.
4. TMS tworzy plik zwrotny **`polish.txt`** — to samo co `exported.txt`, tylko z polskimi tekstami.
5. Patcher pobiera go z API (`GET api.lotro-translator.pl/translations`) i wstrzykuje polskie teksty do plików gry, nadpisując oryginał.

## Co musi być prawdą o `exported.txt`

- **Zawiera zawsze wszystkie teksty z gry** — bo LOTRO trzyma wszystkie teksty jednego języka w jednym pliku `.dat`. Jeśli ktoś ręcznie usunie z `exported.txt` choć jeden wiersz, plik nie nadaje się do użytku.
- **Reprezentuje teksty z jednej, konkretnej wersji gry.** Teoretycznie można by trzymać w archiwum na dysku google kolejne wersje (`exported-49.txt`, `exported-49_1.txt`, …), ale nie ma takiej potrzeby.

## Eksport to wąskie gardło projektu

Skoro eksport wymaga Windowsa z kartą graficzną, potrzebny jest prawdziwy komputer albo dobrze skonfigurowana maszyna wirtualna w chmurze.

- Własny komputer jest prawie darmowy, ale `exported.txt` z nowej wersji gry (np. 50.0.1) trafi do TMS dopiero wtedy, gdy admin ręcznie go wgra - co może potrwać.
- Automat (VM lub komputer chodzący 24/7) jest technicznie możliwy, ale to realny, stały koszt.

Ważne: nawet pełny automat przyspiesza tylko **dostarczenie nowego angielskiego** do TMS. Przetłumaczenie i zatwierdzenie zmienionych tekstów i tak zajmuje ludziom czas. Dlatego zawsze będzie okno, w którym gra ma już nowy angielski tekst, a my mamy stare polskie tłumaczenie. Automatyzacja tego problemu z AI nie jest odpowiednia i profesjonalna, ponieważ nie ma gwarancji że AI wpuściłby dobry kontekstowo tekst. Maximum automatyzacji to mogła by być propozycja od AI do zatwierdzenia przez tłumacza, co i tak nie rozwiązuje problemu.

To okno zabezpiecza `source_digest` (ostatnia kolumna). Przykład:

```
wersja 49.1 (stan przy tłumaczeniu)
123||321||We go to Mordor         → PL: Idziemy do Mordoru

wersja 49.2 (update od SSG)
123||321||We won't go to Mordor   → PL: Idziemy do Mordoru   ← polski tekst od teraz kłamie. Jeżeli to opis questa, zblokowałby komuś gameplay doszczętnie.
```

Skrót angielskiego tekstu w grze już nie zgadza się ze skrótem zapisanym przy tłumaczeniu, więc Patcher nie wgrywa polskiego wiersza. Gracz widzi prawdziwy, aktualny angielski, a nie nieaktualny polski. Gdy tłumacze zaktualizują ten tekst w TMS, nowy `polish.txt` dostanie nowy skrót i polski wróci. Wszystko dzięki braku zgodnosci `source_digest` po aktualizacji tekstu przez SSG.