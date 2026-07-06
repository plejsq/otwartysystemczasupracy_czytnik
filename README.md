# Otwarty System Czasu Pracy — Czytnik

Firmware i otwarta specyfikacja sprzętowa terminala rejestracji czasu pracy (RCP)
na karty MIFARE — część projektu **Otwarty System Czasu Pracy**: otwartego,
w pełni on-premise systemu RCP dla polskich szpitali i ochrony zdrowia.

🌐 Strona projektu: [otwartysystemczasupracy.pl](https://otwartysystemczasupracy.pl)
🖥️ Oprogramowanie serwerowe: [otwartysystemczasupracy_serwer](https://github.com/plejsq/otwartysystemczasupracy_serwer)

## Założenia projektowe

Specyfikacja terminala wynika wprost z wymagań powtarzających się w polskich
przetargach szpitalnych na systemy RCP:

- odczyt kart **13,56 MHz ISO 14443A**: MIFARE Classic / Plus / **DESFire EV3**,
  z **chronionych sektorów i plików** (klucze 3DES/AES128, dywersyfikacja, MAD) —
  identyfikacja po samym UID karty jest w przetargach zakazana,
- **Ethernet + PoE 802.3af**, szyfrowana komunikacja z serwerem (TLS),
- **bufor offline** zdarzeń przy zaniku łącza, automatyczna synchronizacja po jego powrocie,
- zegar RTC + synchronizacja **NTP**,
- tryby rejestracji: **wejście / wyjście / wyjście służbowe / wyjście prywatne**,
- wyświetlacz + sygnalizacja optyczno-akustyczna, ochrona przed podwójnym odbiciem,
- wejście sabotażowe, opcjonalne wyjście przekaźnikowe.

## Struktura repozytorium

| Katalog | Zawartość |
|---------|-----------|
| `firmware/` | oprogramowanie terminala (komunikacja z czytnikiem kart, bufor offline, API serwera) |
| `hardware/` | lista komponentów (BOM), schematy połączeń, pliki obudowy do druku 3D |
| `docs/` | instrukcje montażu, konfiguracji i programowania kart |

## Status

🚧 Projekt w budowie — specyfikacja i pierwsze wersje firmware'u w przygotowaniu.
Wymagania sprzętowe i warianty terminala (DIY / gotowe urządzenie) opisujemy na
[stronie projektu](https://otwartysystemczasupracy.pl/hardware-czytnik.html).

## Licencje

- Kod (firmware, narzędzia): **AGPL-3.0** — patrz [LICENSE](LICENSE)
- Dokumentacja sprzętowa (schematy, BOM, obudowy): **CC BY-SA 4.0**
