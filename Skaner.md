# Skaner

Skanery uruchamia się z [szybkiego menu](Szybkie-menu) (kafelki **1 OD-DO**, **2 STREFA**,
**3 LISTA**) albo z menu **Skaner**. Skaner zawsze pracuje na **VFO B**, więc VFO A zostaje
nietknięte. Po zatrzymaniu (czerwona słuchawka) VFO B wraca dokładnie do ustawień sprzed skanu.
Przy włączonym dual watch skaner co chwilę na krótko zagląda też na drugie VFO (FM, AM i DMR).
W czasie skanowania nadawanie jest zablokowane.

## Skaner zakresu

<img src="https://github.com/banas-grzegorz/RT-4D-Firmware/raw/main/media/scan_range.gif" width="540">

Na ekranie widać, co jest przeszukiwane, ile już znaleziono i **panoramę pasma**: słupki pokazują,
o ile sygnał wystaje ponad szum. Trójkąty nad osią to znalezione częstotliwości, kreski pod osią
to ignorowane.

Gdy na częstotliwości pojawi się sygnał, skaner nie zatrzymuje się od razu. Najpierw sprawdza
(`SŁUCHAM 25K?`), czy to **mowa**, a nie sama nośna albo zakłócenie, i sam dobiera szerokość
kanału 12,5 / 25 kHz. Potem słucha, a po zaniku sygnału czeka (`CZEKAM 4S`) i rusza dalej:

<img src="https://github.com/banas-grzegorz/RT-4D-Firmware/raw/main/media/scan_found.png" width="540">

Jeśli częstotliwość jest na liście kategorii, pod nią pojawia się jej nazwa.

### Kafelki skanera zakresu

<img src="https://github.com/banas-grzegorz/RT-4D-Firmware/raw/main/media/scan_tiles.png" width="540">

| Kafelek | Działanie |
|---|---|
| **OD / DO** | granice zakresu: cztery cyfry to MHz z jednym miejscem po przecinku (1500 = 150,0 MHz) |
| **KROK** | od 5 kHz do 100 kHz (5 / 6,25 / 8,33 / 10 / 12,5 / 20 / 25 / 50 / 100) |
| **MOD** | FM albo AM (lotnictwo) |
| **CZUŁ.** | czułość: niska / średnia / wysoka |
| **PASMO** | 12,5 kHz, 25 kHz albo AUTO |
| **DMR** | sygnał cyfrowy: pomijaj albo próbuj dekodować jako DMR |
| **SZYBK.** | szybkość przeszukiwania |
| strona 2 | czas czekania (2 / 5 / 10 s albo stój), liczba ignorowanych, jedno/dwa VFO, wybór zakresu |

Zakresów może być **do ośmiu**. Dodaje się je i edytuje w menu **Skaner → Zakresy**.

## Skaner kategorii

<img src="https://github.com/banas-grzegorz/RT-4D-Firmware/raw/main/media/scan_cats.gif" width="540">

Skaner przechodzi po gotowej liście ponad 300 nazwanych częstotliwości (śląski wyciąg z rejestru
UKE), pogrupowanych w 15 kategorii: lotnictwo, kolej, straż, pogotowie, policja/służby, wojsko,
leśnictwo, komunikacja, górnictwo, prąd/gaz/woda, firmy, ochrona, krótkofalowcy, PMR i CB, inne,
cyfrowe. Na ekranie widać kategorię, nazwę, częstotliwość i pozycję na liście.

<img src="https://github.com/banas-grzegorz/RT-4D-Firmware/raw/main/media/scan_categories.png" width="540">

Kategorie zaznacza się w menu **Skaner → Kategorie** albo kafelkiem **KATEG.** podczas
skanowania. Wejście w kategorię pokazuje jej częstotliwości. Z listy można dostroić się do każdej
z nich jako FM, AM albo DMR.

## Skan strefy

Kafelek **2 STREFA** przegląda kanały bieżącej strefy z pamięci i zatrzymuje się na tym, na
którym jest ruch.

## Menu Skaner

<img src="https://github.com/banas-grzegorz/RT-4D-Firmware/raw/main/media/scan_menu.png" width="540">

| Pozycja | Co tu jest |
|---|---|
| **Skanuj kategorie** | start skanera kategorii (z liczbą zaznaczonych) |
| **Skanuj zakres** | start skanera zakresu |
| **Kategorie** | zaznaczanie kategorii, przegląd częstotliwości |
| **Zakresy** | do 8 zakresów: dodaj, edytuj (na kafelkach), usuń |
| **Worki** | wyniki skanowań: każdy skan zakresu odkłada znalezione częstotliwości do „worka”. Worek można przejrzeć, posłuchać pozycji, usunąć ją, dodać do ignorowanych albo **przeskanować sam worek** |
| **Ignorowane** | lista pominiętych częstotliwości: posłuchaj albo usuń z listy |

Ustawienia skanera i worki zostają w pamięci radia po wyłączeniu.
