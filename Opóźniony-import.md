# Opóźniony import — co kosztuje

Eksport z gry robi człowiek na Windowsie, więc między patchem SSG a wgraniem świeżego `exported.txt` do TMS zawsze jest okno. Ten artykuł mówi, dlaczego tego okna nie da się tanio zamknąć i co w nim realnie tracimy — a czego nie.

## Eksport to wąskie gardło projektu

Skoro eksport wymaga Windowsa z kartą graficzną, potrzebny jest prawdziwy komputer albo dobrze skonfigurowana maszyna wirtualna w chmurze.

- Własny komputer jest prawie darmowy, ale `exported.txt` z nowej wersji gry (np. 50.0.1) trafi do TMS dopiero wtedy, gdy admin ręcznie go wgra — co może potrwać.
- Automat (VM lub komputer chodzący 24/7) jest technicznie możliwy, ale to realny, stały koszt.

Ważne: nawet pełny automat przyspiesza tylko **dostarczenie nowego angielskiego** do TMS. Przetłumaczenie i zatwierdzenie zmienionych tekstów i tak zajmuje ludziom czas. Dlatego zawsze będzie okno, w którym gra ma już nowy angielski tekst, a my mamy stare polskie tłumaczenie.

Automatyzacja tego problemu przy pomocy AI nie jest ani sensowna, ani profesjonalna — nie ma gwarancji, że AI wypuści tekst poprawny kontekstowo. Maksimum, na co można pozwolić, to propozycja od AI do zatwierdzenia przez tłumacza, co i tak nie usuwa problemu.

To okno zabezpiecza `source_digest` — [ostatnia kolumna pliku](Import-eksportu-z-gry-(exported.txt)). Przykład:

```
wersja 49.1 (stan przy tłumaczeniu)
123||321||We go to Mordor         → PL: Idziemy do Mordoru

wersja 49.2 (update od SSG)
123||321||We won't go to Mordor   → PL: Idziemy do Mordoru   ← polski tekst od teraz kłamie. Jeżeli to opis questa, zablokowałby komuś rozgrywkę.
```

Skrót angielskiego tekstu w grze już nie zgadza się ze skrótem zapisanym przy tłumaczeniu, więc Patcher nie wgrywa polskiego wiersza. Gracz widzi prawdziwy, aktualny angielski, a nie nieaktualny polski. Gdy tłumacze zaktualizują ten tekst w TMS, nowy `polish.txt` dostanie nowy skrót i polski wróci.

## Czym grozi opóźniony import — a czym nie

**Graczowi — niczym.** Dzięki `source_digest` tekst, którego angielski się zmienił, nie zostaje wgrany. Gracz widzi aktualny angielski, niezależnie od tego, czy admin coś zrobił.

Jest jeden bardzo rzadki wyjątek. Jeżeli nowy angielski tekst jest dokładnie taki sam jak polski tekst, który nasz Patcher wcześniej wgrał w to miejsce (na przykład nazwa zostawiona kiedyś po angielsku, jak „Westfold”), Patcher weźmie go za swój tekst i wgra na jego miejsce aktualne tłumaczenie. Żeby ten wyjątek był jak najmniejszy, Patcher rozpoznaje starsze zatwierdzone teksty z serwera tylko wtedy, gdy zatwierdzono je po ostatniej zmianie angielskiego w tym wierszu (decyzja z 19.12.2026, #1728). Za moment tej zmiany system bierze rejestrację wersji gry, która ją przyniosła, więc tekst zatwierdzony między rejestracją tej wersji a jej importem też liczy się jako zatwierdzony po zmianie.

**Tłumaczom — pracą do obejrzenia drugi raz.** Do czasu importu TMS nie wie, że wyszła nowa wersja, więc:

- tłumacz tłumaczy i zatwierdza teksty, których angielski w grze wygląda już inaczej;
- nowych tekstów nie ma w systemie, więc nikt ich nie tłumaczy;
- plik dla graczy jest pełen wierszy, które Patcher i tak odrzuci.

**Nic z tej pracy nie jest kasowane.** Po imporcie taki wiersz dostaje status „Do ponownego sprawdzenia”, polski tekst zostaje na miejscu, a obok niego pojawia się angielski, pod który był pisany. Ile z tej pracy naprawdę przepadło, zależy wyłącznie od tego, co zrobiło SSG:

- przecinek, literówka, dopisany na początku nick gracza — tłumaczenie jest nadal dobre, recenzent zatwierdza je bez jednej zmiany i wraca do gry;
- przepisane zdanie — trzeba je poprawić, ale startuje się z gotowego tekstu, nie z pustego pola.

Cena, którą płacimy zawsze, jest inna: dopóki ktoś tego wiersza nie zatwierdzi ponownie, wypada on z pliku dla graczy i gracz widzi angielski — nawet jeśli poszło o jeden przecinek. To świadomy koszt `source_digest`: system nie ma jak ocenić, czy zmiana angielskiego jest kosmetyczna. Od tej oceny jest człowiek. Szczegóły w [Mechanizmie diff](Mechanizm-diff).

Import to nie mechanizm bezpieczeństwa. Import to moment, w którym statusy w TMS znów odzwierciedlają rzeczywisty stan i tłumacze siadają do tego, co realnie się zmieniło. Właśnie dlatego statusy tłumaczeń są prawdziwe: nikt nie tłumaczy tego, co zostało zaktualizowane, bo po imporcie system to wie.

## Powiązane artykuły

- **[Czym jest exported.txt](Import-eksportu-z-gry-(exported.txt))** — po co jest eksport i co znaczy `source_digest`.
- **[Import exported.txt do TMS](Import-do-TMS)** — kto importuje i co import sprawdza.
- **[Wersja gry — GameVersion](Wersja-gry-‐-GameVersion)** — skąd wiemy, że wyszła nowa wersja.
