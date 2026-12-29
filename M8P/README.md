# Migracja sterowania PAROL6 na BTT Manta M8P V2.0

Status (2026-12-29): etap planowania. Firmware nie został jeszcze napisany, nic nie sprawdzono na sprzęcie.

## Sprzęt
- Płyta: BIGTREETECH Manta M8P V2.0 (STM32H723ZET6) zamiast płyty PAROL6 (STM32F446RE).
- Sterowniki: 6x TMC5160T V1.0, SPI, R_SENSE 0.075 (jak w oryginale).
- Zasilanie 24 V; nie używać osobnego wejścia HV.
- Moduł: Raspberry Pi CM4, 2 GB RAM, Lite, Wi-Fi (CM4102000), system na karcie microSD, do kupienia.

## Plan firmware
Decyzja (2026-12-30): firmware piszemy od nowa jako modułowy projekt PlatformIO dla Manta M8P V2 (nie port). Klipper odpada. Niczego jeszcze nie zaimplementowano.
Oryginał (`PAROL6 control board main software`, też PlatformIO, STM32F446RE) służy jako punkt odniesienia.

Proponowane etapy:
1. Projekt PlatformIO dla STM32H723ZE (sprawdzić obsługę płytki, ew. własna definicja), wgrywanie i diagnostyka.
2. Sterowniki TMC5160 po SPI i ruch jednej osi.
3. Sześć osi, krańcówki, homing, E-stop.
4. Komunikacja z komputerem / CM4.
5. Wejścia, wyjścia, CAN (chwytak).

Założenie (propozycja, niepotwierdzone): zachowujemy protokół komunikacji i sekwencję homingu oryginału, żeby działało obecne oprogramowanie PAROL6.

## Zakupy
- Decyzja (2026-12-29): CM4 2 GB Lite (CM4102000), karta microSD i radiator, zamiast CB1 i CM5.
- STLINK-V3MINIE opcjonalnie, do debugowania przez SWD (J24 na M8P: 1 3V3, 2 SWDIO, 3 GND, 4 SWCLK, 5 RESET;
  potrzebna przejściówka STDC14 1,27 mm na goldpiny 2,54 mm).
- Do dwóch czujników indukcyjnych: diody 1N4148.

Źródła: pinout i schemat z github.com/bigtreetech/Manta-M8P (V2.0/Hardware), `iodefs.h` i `motor_init.cpp` z repo PAROL6.

## Silniki (TMC5160T V1 w trybie SPI, 4 zworki na gniazdo)

| Oś | Gniazdo | STEP | DIR | CS | EN | STOP | Prąd max w kodzie (mA) |
|----|---------|------|-----|----|----|------|------------------------|
| J1 | M1 | PE6  | PE5  | PC13 | PC14 | PF4  | 2000 |
| J2 | M2 | PE2  | PE1  | PE3  | PE4  | PF3  | 2000 |
| J3 | M3 | PB8  | PB7  | PB9  | PE0  | PF2  | 1900 |
| J4 | M4 | PB4  | PB3  | PB5  | PB6  | PF1  | 1700 |
| J5 | M5 | PG13 | PG12 | PG14 | PG15 | PF0  | 1700 |
| J6 | M6 | PG9  | PD7  | PG10 | PG11 | PC15 | 965 |

- SPI sterowników (programowe): MOSI PG6, MISO PG7, SCK PG8.
- EN: oryginał ma jeden wspólny pin, na M8P jest 6 osobnych.
- Firmware ustawia 85% prądu max, R_SENSE 0.075.
- Kierunki (`direction_reversed`) trzeba potwierdzić przy pierwszym uruchomieniu.

## Czujniki (3 krańcówki mechaniczne, 3 indukcyjne NPN NO 24 V)

Wejście STOP: podciągnięcie 10k do 3,3 V, 0,1 uF, 1k szeregowo do MCU. Zasilanie na złączu to 5 V. Nie znosi 24 V.

- **Krańcówki:** w oryginale są podłączone do 24 V i sygnału. Na M8P: tylko między sygnał (STOP) a GND.
- **Indukcyjne:** zasilanie 24 V z zasilacza, GND wspólne. Sygnał przez diodę (katoda od strony czujnika, anoda do STOP), np. 1N4148. Przed podłączeniem zmierzyć czujnik i sprawdzić poziom niski za diodą (ma być wyraźnie poniżej 1 V).
- Jeden czujnik może iść na złącze Proximity (PD8), które według instrukcji obsługuje NPN 24 V.
- Polaryzacje `limit_switch_trigger` trzeba ustawić od nowa po pomiarze.

## Pozostałe (propozycja)

| Funkcja | Oryginał | M8P |
|---------|----------|-----|
| E-stop | PB14 | PF11 (EXP1), styk do GND; poziom do sprawdzenia w kodzie |
| Wyjście 1 / 2 | PC13 / PB7 | FAN0 PF7 / FAN1 PF9 na 24 V (sprawdzić zabezpieczenie cewki zaworu) |
| Wejścia 1 / 2 (izolowane 24 V) | PB6 / PB5 | brak izolacji na M8P, potrzebne zewnętrzne transoptory |
| CAN (chwytak) | CAN1 | PD0 / PD1 |
| Przycisk zasilania, pomiar VBUS | PC10, PC14, PB0 | brak odpowiednika, do usunięcia z kodu |

E-stop na MCU to zatrzymanie programowe. Odłączenie 24 V silników powoduje, że ramię może opaść.

## Komunikacja i wgrywanie

USB mikrokontrolera idzie przez hub tylko do modułu CB1/CM4. Gniazdo USB-C na płycie nie łączy się z MCU.

- CM4 jako host lub mostek do komputera.
- Wgrywanie: z CM4 po USB (tryb DFU, do sprawdzenia na sprzęcie) albo ST-Link przez złącze SWD.
