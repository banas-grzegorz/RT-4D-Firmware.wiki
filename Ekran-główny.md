# Ekran główny

<img src="https://github.com/banas-grzegorz/RT-4D-Firmware/raw/main/media/main.png" width="540">

## Dwa VFO

Na ekranie są dwa VFO, **A** i **B**, jedno pod drugim. Aktywne VFO ma wypełniony klawisz
z literą i pełną treść. Drugie jest wyszarzone, chyba że działa dual watch. **Zielona
słuchawka** przełącza aktywne VFO. W ustawieniach można też wybrać widok z jednym VFO.

Wiersz VFO pokazuje:

- **częstotliwość** albo, na kanale z pamięci, **nazwę kanału**, częstotliwość i strefę,
- ustawienia: CTCSS (`CT`) i blokadę szumów (`SQL`),
- **pasek poziomu audio** tego, co właśnie słychać,
- **S-metr** z prawej: od S0 do S9+40 dB, w DMR odczyt z modułu cyfrowego.

Podczas odbioru wiersz zmienia się w widok rozmowy: w FM pojawia się nagłówek `RX` i usłyszany
ton CTCSS, w DMR nazwa rozmówcy i grupa (zob. [DMR](DMR)).

## Pasek stanu

Na górze ekranu: modulacja (`FM`, `AM`, `DMR`, a podczas odbioru `RX`/`TX`), szerokość kanału
(12,5K / 25K, dla radia FM `WFM`) albo szczelina DMR, przesunięcie przemiennika (+/−), moc
nadawania (1W/5W), kopertka z liczbą nieprzeczytanych wiadomości, znaczek dual watch i bateria.

## Wpisywanie częstotliwości

<img src="https://github.com/banas-grzegorz/RT-4D-Firmware/raw/main/media/freq_entry.gif" width="540">

Na VFO wystarczy zacząć wpisywać cyfry. Częstotliwość pojawia się od razu w wierszu VFO,
niewpisane cyfry są podkreślone. **Zielona słuchawka** zatwierdza (brakujące cyfry to zera),
strzałka albo `*` kasuje ostatnią cyfrę.

## VFO i kanały

`#` przełącza aktywne VFO między trybem częstotliwości a kanałami z pamięci. Na kanałach
strzałki zmieniają kanał w obrębie bieżącej strefy. Kanały wybiera się też z menu
**Kanały**, gdzie strefy są rozwijane jak akordeon:

<img src="https://github.com/banas-grzegorz/RT-4D-Firmware/raw/main/media/channels.png" width="540">

## Dual watch

Z dual watch radio słucha obu VFO naraz i przełącza się na to, na którym coś się dzieje. Działa
dla FM + FM, DMR + DMR i w trybie mieszanym FM + DMR. Moduł DMR jest wtedy usypiany i budzony,
żeby nie zagłuszał toru analogowego. Gdy na drugim VFO pojawi się rozmowa, jego klawisz się
wypełnia, a S-metr pokazuje ostatni zmierzony tam poziom. Włącza się kafelkiem **DW**
w [szybkim menu](Szybkie-menu).

## Negatyw

<img src="https://github.com/banas-grzegorz/RT-4D-Firmware/raw/main/media/negative.png" width="540">

Cały interfejs można odwrócić: jasne znaki na ciemnym tle. **Ustawienia → Wyświetlacz → Negatyw**.
