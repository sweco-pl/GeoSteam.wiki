# Korzystanie z GUI

Uruchomienie bez argumentów (`python -m geosteam`, `GeoSteam.exe` lub `uruchom.bat`) otwiera okno aplikacji (Tkinter).

## Główne funkcje okna

- **Wyszukiwanie zbiorów danych (EZiUDP)** — filtrowanie po rodzaju jednostki (wszystkie/centralne/województwa/powiaty/gminy), kodzie TERYT, temacie INSPIRE i nazwie zbioru. Wyniki pokazują zbiory danych wraz z dostępnymi usługami.
- **Wybór usługi WFS i warstw** — po wskazaniu zbioru GUI pobiera `GetCapabilities` wybranej usługi i listę dostępnych warstw (nazwa + tytuł), które można zaznaczyć do pobrania.
- **Lista źródeł** — zarządzanie już skonfigurowanymi źródłami: dodawanie, edycja, usuwanie, podgląd daty ostatniej aktualizacji.
- **Scenariusze** — zapisywanie bieżącej konfiguracji jako nazwanego scenariusza, wczytywanie innego scenariusza, dopisywanie nowego źródła do zapisanego scenariusza.
- **Uruchamianie aktualizacji** — ręczne odpalenie aktualizacji wszystkich lub wybranych źródeł, z podglądem postępu na żywo (log) i możliwością zatrzymania w trakcie.
- **Harmonogram** — włączenie cyklicznej aktualizacji co N minut bez potrzeby trzymania okna otwartego cały czas (patrz [Tryb konsolowy i harmonogram](Tryb-konsolowy-i-harmonogram)).
- **Ustawienia** — m.in. format raportu (`xlsx`, `txt`, `txt i xlsx`), folder raportów, włączenie wersjonowania danych (patrz niżej).

## Wersjonowanie danych

Gdy w ustawieniach włączone jest **wersjonowanie danych**, a aktualizacja wykryje realne zmiany w warstwie (dodane/usunięte/zmienione obiekty), poprzednia wersja warstwy nie jest nadpisywana — zostaje zachowana w tym samym pliku GeoPackage jako dodatkowa warstwa o nazwie `<warstwa>__<data>_<godzina>`. Gdy wersjonowanie jest wyłączone (domyślnie), warstwa jest po prostu nadpisywana nową wersją.

## Przebieg jednej aktualizacji źródła (co dzieje się „pod maską”)

1. Pobranie `GetCapabilities` usługi WFS i ustalenie wersji protokołu.
2. Dla każdej warstwy źródła: pobranie obiektów przez `GetFeature` (stronami po 1000 rekordów, próba kolejnych formatów GML aż do skutku).
3. Wczytanie poprzedniej wersji warstwy z lokalnego GeoPackage (jeśli istnieje).
4. Porównanie obiektów przed/po (po geometrii i atrybutach) — wynik: bez zmian / zmienione / dodane / usunięte.
5. Zapis nowej wersji warstwy (ewentualnie archiwizacja starej, patrz wyżej).
6. Dopisanie wyniku do raportu końcowego.

Pusta odpowiedź z usługi (0 obiektów) **nie nadpisuje** istniejącej warstwy — traktowana jest jako prawdopodobna awaria usługi, a stara wersja warstwy pozostaje bez zmian.

## Zobacz też

- [Konfiguracja źródeł danych](Konfiguracja-zrodel)
- [Raporty i porównywanie zmian](Raporty-i-porownywanie-zmian)
