# DMR

Kanał DMR wybiera się z pamięci albo na VFO kafelkiem **MOD**. Szczelinę czasową, kod koloru
i klucz szyfrowania zmienia się w [szybkim menu](Szybkie-menu).

## Odbiór rozmowy

<img src="https://github.com/banas-grzegorz/RT-4D-Firmware/raw/main/media/dmr_call.png" width="540">

Podczas rozmowy wiersz VFO pokazuje:

- **kto mówi**: nazwę z kontaktów, a gdy jej nie ma, **talker alias** wysłany przez stację
  (długie nazwy przewijają się),
- **numer ID i grupę** (`2601234 > POLSKA`),
- S-metr odczytany z modułu DMR.

W czasie nadawania widać nazwę grupy albo kontaktu, do którego się mówi. Przy PTT radio czeka na
zgodę sieci i daje ton zezwolenia (1200 Hz), a po nadawaniu roger beep.

Odbiór rozmów prywatnych: jeśli w ciągu 3 sekund od rozmowy prywatnej naciśniesz PTT, odpowiedź
pójdzie prywatnie do rozmówcy.

## Przemiennik sprawdza status

<img src="https://github.com/banas-grzegorz/RT-4D-Firmware/raw/main/media/dmr_status.png" width="540">

Kiedy przemiennik albo inna stacja robi **radio check** Twojego ID, radio odpowiada automatycznie
i na 3 sekundy pokazuje komunikat. Skanera ani dual watch to nie przerywa.

## Kontakty

<img src="https://github.com/banas-grzegorz/RT-4D-Firmware/raw/main/media/contacts.png" width="540">

Menu **Kontakty** zawiera grupy i osoby z codeplugu. Z listy można od razu zadzwonić
(widok rozmowy pojawia się już przy wywołaniu) albo wpisać numer z klawiatury.

## Monitor i nasłuch

Kanał może być ustawiony w codeplugu jako **monitor**: radio odbiera wtedy wszystkie grupy na
częstotliwości, nie tylko własną. W dual watch i podczas skanowania moduł DMR pracuje w tym
trybie, a przerywają go tylko prawdziwe rozmowy, nie sama aktywność na kanale.

## Szyfrowanie

Klucze ARC4, AES-128 i AES-256 pochodzą z codeplugu i wybiera się je kafelkiem **klucz**
w szybkim menu (przytrzymanie kafelka wyłącza szyfrowanie). Pamiętaj, że w pasmach
amatorskich szyfrowanie jest niedozwolone.

## Audio DMR

W **Ustawienia → Cyfra (DMR)**: odszumianie RX i TX, czułość mikrofonu i głośność.
