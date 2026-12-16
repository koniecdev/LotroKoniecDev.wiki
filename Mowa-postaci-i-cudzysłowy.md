# Mowa postaci i cudzysłowy

Jak w polskim tłumaczeniu zapisać słowa postaci i cytaty, żeby tekst wyglądał w grze tak jak oryginał.

## Mowa postaci zostaje w apostrofach `'`

W LOTRO apostrof oznacza mowę postaci. Dzięki niemu w oknie zadania od razu widać, co mówi postać, a co jest opisem albo celem. Polszczyzna normalnie tak nie zapisuje dialogu, ale tu trzymamy się konwencji gry, a nie typografii języka.

Zasady:

- Mowa zaczyna się i kończy apostrofem `'`, tak jak w angielskim.
- Gdy mowa ma kilka akapitów, każdy akapit zaczyna się od `'`, a zamyka się tylko ostatni. Dokładnie jak w oryginale.
- Zwykły apostrof `'`, a nie „…”, nie ’ i nie `"`.

```
EN: 'The Age of the Elves is over.'
PL: 'Czas elfów dobiegł końca.'

EN: 'First we rest.\n\n'Then we ride to Bree.'
PL: 'Najpierw odpoczniemy.\n\n'Potem ruszymy do Bree.'

EN: Strider says, 'Get set...'
PL: Obieżyświat mówi: 'Uwaga...'
```

Dlaczego tak, a nie po polsku:

- Tak robią wszystkie inne języki gry. Oficjalne wersje niemiecka i francuska oraz fanowskie tłumaczenie hiszpańskie zostawiają apostrof w ponad 99% wypowiedzi, które w oryginale go mają.
- Rosyjski zespół fanów, odkąd sam tłumaczy, też trzyma się oryginału. Starsza część ich gry jest bez apostrofów, bo tłumaczył ją wcześniej kto inny. Zespół mówi, że problemy z wyglądem tekstu w grze pojawiają się wtedy, gdy struktura tekstu odbiega od oryginału.

## Znaku `"` nie używamy nigdy

W angielskich tekstach gry nie ma ani jednego `"`. Nie wpisujemy go też w polskim, ani w mowie, ani w cytacie.

## Inne cytaty: polskie „…”

Tytuł, nazwę albo słowo, które angielski bierze w apostrofy, ale które nie są mową, piszemy w polskich cudzysłowach „…”. To samo dotyczy nazw, które gra wstawia w miejsce `<--DO_NOT_TOUCH!-->`: nazwy kompanii, plemienia, rangi, pokoju czatu, zadania, przepisu albo słowa do wpisania w okienku potwierdzenia.

```
EN: Find the book 'Tales of the North'
PL: Znajdź książkę „Opowieści z Północy”

EN: There is no rank with the name '<--DO_NOT_TOUCH!-->'.
PL: Nie ma rangi o nazwie „<--DO_NOT_TOUCH!-->”.
```

Decyduje to, co stoi w apostrofach, a nie sam znacznik. W wiadomościach czatu, takich jak `You say, '<--DO_NOT_TOUCH!-->'` albo `<--DO_NOT_TOUCH!--> tells you, '<--DO_NOT_TOUCH!-->'`, znacznik to czyjeś słowa, więc apostrofy zostają, jak przy każdej mowie.

Cudzysłów zamyka górny znak ”, a nie `"` z klawiatury.

Kropka stoi za cudzysłowem zamykającym, jak w polskiej pisowni, także wtedy, gdy angielski stawia ją przed apostrofem. Apostrofu z angielskiego nie przepisujemy (decyzja z 16.12.2026):

```
EN: ...the missing page of 'The Watch Against the Night.'
PL: ...brakującą stronę „Straży Przeciw Nocy”.
```

Edytor na razie pokazuje przy takim końcu ostrzeżenie o apostrofie ([#1755](https://github.com/koniecdev/LotroKoniecDev/issues/1755)). Kliknij „Zapisz mimo to”: recenzent nie cofnie za to wiersza.

## Powiązane artykuły

- **[Zasady tłumaczenia](Zasady-tłumaczenia)**: znaczniki, styl i nazwy, czyli reszta zasad dla tłumaczy.
- **[Słownik](Słownik)**: ustalone tłumaczenia nazw.
- **[Czym jest exported.txt](Import-eksportu-z-gry-(exported.txt))**: skąd biorą się teksty gry i co znaczy każda kolumna wiersza.
