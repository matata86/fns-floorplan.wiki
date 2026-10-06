# Karta nie jest znaleziona po instalacji

## Co widzisz

Selektor kart nie wyświetla FNS Floorplan albo pulpit pokazuje błąd zamiast karty.

## Dlaczego tak się dzieje

Integracja rejestruje kartę podczas uruchamiania Home Assistanta, a przeglądarka trzyma stare pliki frontendu w pamięci podręcznej, dopóki ich nie wyczyścisz. Nie potrzebujesz zasobu pulpitu, integracja dodaje kartę sama.

## Co zrobić

1. Zrestartuj Home Assistanta po instalacji.
2. Odśwież stronę w przeglądarce z wyczyszczeniem pamięci podręcznej (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>). W aplikacji mobilnej wyczyść pamięć podręczną w ustawieniach aplikacji.
3. Otwórz **Ustawienia, Urządzenia oraz usługi** i sprawdź, czy FNS Floorplan jest na liście i załadowany bez błędów.
4. Jeśli go tam nie ma, dodaj go zgodnie z przewodnikiem instalacji.

## Zobacz też

- [Instalacja](PL-Installation)
- [Pojawia się „Custom element doesn't exist” lub błąd konfiguracji](PL-Help-Custom-Element-Missing)
- [Karta pokazuje starą wersję po aktualizacji](PL-Help-Old-Version-After-Update)
