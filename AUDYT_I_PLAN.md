# MapDron — audyt i plan modernizacji

Data audytu: 2026-11-29
Gałąź robocza: feature/full-modernization
Baza: main

## Stan zastany

Aplikacja jest jednostronicową aplikacją PWA opartą na HTML, CSS i JavaScript. Mapa korzysta z Leaflet i kafelków OpenStreetMap. Dane miejsc i konta są obsługiwane przez Supabase. Trasy drogowe są pobierane z OSRM, a adresy przez Nominatim.

W repozytorium istnieją już:
- mapa z punktami startowymi i miejscami dodanymi przez użytkowników;
- wyszukiwanie lokalizacji zapisanych w bazie;
- konta, logowanie, rejestracja i odzyskiwanie hasła;
- dodawanie, edycja i usuwanie własnych miejsc;
- zdjęcia miejsc i ulubione;
- GPS, wyznaczanie trasy samochodowej, instrukcje głosowe i ponowne wyznaczanie trasy;
- PWA i podstawowy service worker.

## Ustalenia i ryzyka

1. Brakuje pełnego audytu polityk RLS tabel Supabase. Ograniczenia w interfejsie nie zastępują zabezpieczeń po stronie bazy.
2. Konfiguracja zdjęć tworzy publiczny bucket. Publiczne adresy zdjęć oznaczają, że każdy, kto zna URL, może je odczytać. Przed zmianą modelu dostępu trzeba zdecydować, czy zdjęcia mają być publiczne.
3. W edycji miejsca nowe zdjęcia są dopisywane do istniejących, ale brak interfejsu do usuwania lub zmiany kolejności zdjęć.
4. Trasy OSRM są trasami samochodowymi. Nie są nawigacją lotniczą ani pieszą i nie uwzględniają wiarygodnie korków.
5. Wyszukiwanie Nominatim ma ograniczenia użycia. Potrzebne jest ograniczenie częstotliwości zapytań, opóźnienie wyszukiwania i obsługa błędów.
6. Mapa i wyszukiwanie mapowe wymagają internetu. Obecny service worker buforuje podstawowe pliki aplikacji, a nie kafelki mapy ani dane Supabase.
7. MapDron nie rozstrzyga legalności lotu. Strefy i warunki lotu trzeba sprawdzać w oficjalnych systemach PAŻP/DroneTower.
8. Brakuje potwierdzonych testów na urządzeniach fizycznych, testów obciążeniowych, audytu prywatności i zatwierdzonych dokumentów prawnych.

## Plan realizacji

### Etap 1 — stabilność i bezpieczeństwo
- przejrzeć strukturę tabel i polityki RLS Supabase;
- sprawdzić obsługę błędów, stany ładowania i zachowanie przy braku sieci;
- zweryfikować formularze, walidację, uprawnienia właściciela i upload zdjęć;
- dodać testy regresji kluczowych przepływów.

### Etap 2 — mapa i nawigacja
- rozdzielić wyszukiwanie miejsc od wyszukiwania adresów;
- dodać czytelne wyniki wyszukiwania i obsługę pustych wyników;
- usprawnić wybór celu, podgląd trasy, GPS i ponowne wyznaczanie trasy;
- jasno oznaczać tryb samochodowy oraz ograniczenia danych trasowych;
- zapewnić możliwość zamknięcia paneli i anulowania rozpoczętych operacji.

### Etap 3 — miejsca i społeczność
- dopracować edycję i usuwanie miejsc oraz zarządzanie zdjęciami;
- dodać zgłaszanie miejsca do moderacji, statusy i narzędzia administratora;
- dodać profil użytkownika i historię własnych zgłoszeń;
- ograniczyć spam, duplikaty i nadużycia.

### Etap 4 — PWA i jakość
- poprawić instalację i aktualizację PWA;
- dodać sensowny ekran offline bez udawania, że mapa działa bez sieci;
- poprawić dostępność, responsywność i wydajność;
- przeprowadzić testy Android Chrome i innych głównych przeglądarek.

### Etap 5 — wydanie
- polityka prywatności i regulamin;
- kontrola konfiguracji Supabase i limitów;
- testy odbiorcze, kopia zapasowa i lista kontrolna publikacji.

## Kryteria odbioru

Funkcja jest uznana za gotową dopiero po sprawdzeniu scenariusza poprawnego, błędnego i przerwanego przez użytkownika. Nie należy deklarować gotowości produkcyjnej przed zakończeniem testów, audytu RLS i dokumentacji prawnej.

## Zasady zmian

- Prace rozwojowe są prowadzone na gałęzi feature/full-modernization.
- Gałąź main pozostaje nietknięta do czasu testów i świadomego scalenia.
- Nie zmieniamy schematu bazy ani polityk bezpieczeństwa bez potwierdzenia ich aktualnego stanu.
- Nie zapisujemy kluczy uprzywilejowanych ani sekretów w kodzie klienta.
