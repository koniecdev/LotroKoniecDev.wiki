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

Wiersz bez tej kolumny (stary format, 6 kolumn) da się odczytać, ale Patcher go nie wgra. Tej kolumny nigdy nie edytujemy ręcznie — wylicza ją program.

Dlaczego TMS nie może sam pobrać sobie tekstów z plików lotro, tylko trzeba robić te pośrednictwo przez patcher?
No bo to nie możliwe. Lotro to windows only gierka komputerowa. Trzeba wchodzić w jej launcher, który sie odpala tylko z directX'em, by ją aktualizować. Ma dużą wagę parudziesięciu gigabajtów. Wymaga de facto przynajmniej windowsa z kartą graficzną, by móc w ogóle mieć na maszynie aktualne pliki lotro. TMS - to aplikacja webowa. Działa w wyizolowanym środowisku uruchomieniowe na najlższejszych możliwych linuxach - tzw konteneryzacja - to fizycznie nie możliwe by TMS "wyciągał" i "wkładał spowrotem tłumaczenia" do gry.
Właśnie dlatego:
klient gry lotro który aktualizuje gre i daje pliki dat: must have windows z directx
nasz patcher - potrafi exportować surowy tekst z dat - i wstrzykiwać polskie teksty spowrotem do dat - też windows only.
nasz TMS - webowa aplikacja żyjąca na wyizolowanych środowiskach linuxowych - tzw kontenerach
to poprawna architektura - program konsolowy windows - patcher - jest w stanie poprosić serwis internetowy (API TMS) - o cokolwiek. Więc patcher po stworzeniu exported.txt - umożliwia wgranie go do TMS i tłumaczenie, a TMS umie tworzyć "zwrotny" - polish.txt - który jest tym samym co exported.txt, tylko z tłumaczeniami, i patcher umie go wsadzić do pliku dat, nadpisując oryginalne pliki gry.