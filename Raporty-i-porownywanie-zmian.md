# Raporty i porównywanie zmian

Po każdej aktualizacji (zarówno z GUI, jak i w trybie `--aktualizuj`) GeoSteam zapisuje raport opisujący, co się zmieniło w każdej warstwie każdego źródła.

## Lokalizacja i format

- Domyślnie raporty trafiają do folderu **`raporty/`** obok programu. Można to zmienić w ustawieniach (`folder_raportow`).
- Nazwa pliku: `raport_<RRRR-MM-DD_GG-MM-SS>.txt` i/lub `.xlsx`, zależnie od wybranego formatu (`format_raportu`: `xlsx`, `txt`, albo `txt i xlsx`).

## Raport tekstowy (`.txt`)

Zawiera:
- nagłówek z godziną startu,
- sekcję **PODSUMOWANIE** — jedna linia na warstwę, np. `PRG / A01_Granice_wojewodztw: przed 16, po 16, bez zmian 16, zmienione 0, dodane 0, usunięte 0`,
- sekcję **DZIENNIK** — pełny log przebiegu (identyczny z tym, co widać na żywo w GUI/konsoli).

## Raport Excel (`.xlsx`)

Dwa arkusze:
- **Podsumowanie** — jeden wiersz na warstwę: źródło, plik, warstwa, data, liczby obiektów przed/po, liczba bez zmian/zmienionych/dodanych/usuniętych, status (`OK`, `PUSTA: brak obiektów`, `BŁĄD: ...`), uwaga o ewentualnym obcięciu listy zmian.
- **Zmiany** — szczegółowa lista zmienionych/dodanych/usuniętych obiektów (źródło, warstwa, typ zmiany, atrybuty, diagnoza). Ze względu na rozmiar arkusza lista jest ograniczona do **20 000 wierszy na warstwę** (nadmiar jest tylko zliczany, zaznaczony w kolumnie „Uwaga”).

## Jak GeoSteam rozpoznaje zmiany

Logika porównania (`geosteam/porownanie.py`) działa na obiektach z poprzedniej i nowej wersji warstwy:

1. Dla każdego obiektu liczony jest **skrót (hash)** geometrii (znormalizowanej) i atrybutów — pola techniczne (`geometry` liczone osobno, `data_pobrania`, `godzina_pobrania`, `fid`, `gml_id`, `id`) są pomijane, żeby nie generować fałszywych zmian.
2. Liczby są ujednolicane do stałej precyzji (`2000` i `2000.0` to ta sama wartość), a braki danych zawsze traktowane jako pusty tekst — różne reprezentacje `None`/`NaN`/`<NA>` między GML a GeoPackage nie liczą się jako zmiana.
3. Obiekty o identycznym skrócie → **bez zmian**. Obiekty z tym samym identyfikatorem, ale innym skrótem → **zmienione** (w raporcie Excel widać dokładnie, które atrybuty się różnią — kolumna „zmiana_atrybutow”).
4. Obiekty tylko w nowej wersji → **dodane**, tylko w starej → **usunięte**.
5. Dodatkowo, jeśli dodany i usunięty obiekt leżą bardzo blisko siebie (próg **1 metr** w układzie EPSG:2180), GeoSteam dopisuje w kolumnie „Diagnoza” sugestię, że to prawdopodobnie ten sam obiekt z nieznacznie przeliczoną geometrią (np. po reprojekcji po stronie źródła), a nie realna zmiana danych.

## Pierwsze pobranie warstwy

Gdy warstwa jest pobierana po raz pierwszy (nie ma jeszcze lokalnego GeoPackage), raport pokazuje po prostu `pierwsze pobranie, N obiektów` — bez rozbicia na zmienione/dodane/usunięte.

## Zobacz też

- [Korzystanie z GUI](Uzycie-GUI)
- [Konfiguracja źródeł danych](Konfiguracja-zrodel)
