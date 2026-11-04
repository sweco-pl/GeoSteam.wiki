# Konfiguracja źródeł danych

GeoSteam przechowuje listę źródeł w pliku **`zrodla.json`**, który znajduje się obok programu (obok `geosteam_start.py` / `GeoSteam.exe`). Plik ten można edytować ręcznie albo w całości z poziomu GUI (zakładka źródeł, wyszukiwarka EZiUDP).

## Struktura pliku `zrodla.json`

```json
{
  "folder_danych": "dane",
  "nazwy_warstw": {
    "ms:A01_Granice_wojewodztw": "A01_Granice_wojewodztw"
  },
  "zrodla": [
    {
      "nazwa": "PRG - granice administracyjne (GUGiK)",
      "wfs_url": "https://mapy.geoportal.gov.pl/wss/service/PZGIK/PRG/WFS/AdministrativeBoundaries",
      "plik": "GUGIK_PRG.gpkg",
      "warstwy": ["ms:A00_Granice_panstwa", "ms:A01_Granice_wojewodztw"],
      "ostatnia_aktualizacja": null
    }
  ]
}
```

| Pole | Znaczenie |
|---|---|
| `folder_danych` | Folder (względem lokalizacji programu), w którym zapisywane są pliki GeoPackage ze zbiorami. |
| `nazwy_warstw` | Mapowanie nazwy warstwy w usłudze WFS (z prefiksem, np. `ms:A01_...`) na nazwę warstwy w GeoPackage. Jeśli warstwy nie ma w mapowaniu, prefiks jest po prostu obcinany (`ms:A01_X` → `A01_X`). |
| `zrodla` | Lista źródeł — każde wskazuje jedną usługę WFS i zestaw warstw zapisywanych do jednego pliku GeoPackage. |
| `zrodla[].nazwa` | Czytelna nazwa źródła, widoczna w GUI i raportach. |
| `zrodla[].wfs_url` | Adres usługi WFS (bez parametrów zapytania — GeoSteam sam dobuduje `GetCapabilities`/`GetFeature`). |
| `zrodla[].plik` | Nazwa pliku `.gpkg` w `folder_danych`, do którego trafią warstwy tego źródła. |
| `zrodla[].warstwy` | Lista nazw warstw do pobrania. Pusta lista `[]` oznacza „pobierz wszystkie warstwy dostępne w usłudze”. |
| `zrodla[].ostatnia_aktualizacja` | Ustawiane automatycznie po każdej aktualizacji (znacznik czasu ISO), używane też do informacji w GUI. |

## Wyszukiwanie zbiorów w EZiUDP

Zamiast ręcznie szukać adresów WFS, w GUI dostępna jest wyszukiwarka korzystająca z API EZiUDP (`geosteam/eziudp.py`), która pozwala filtrować zbiory danych po:
- **rodzaju** (`wszystkie`, `centralne`, `wojewodztwa`, `powiaty`, `gminy`),
- **TERYT** (kod jednostki administracyjnej),
- **temacie INSPIRE** (np. `1.4 Jednostki administracyjne`, `1.9 Obszary chronione`),
- nazwie zbioru.

Po znalezieniu zbioru GUI pobiera listę dostępnych usług WFS i warstw (`geosteam/wfs.py`, `GetCapabilities`), a wybrane warstwy można dopisać jako nowe źródło — patrz [Korzystanie z GUI](Uzycie-GUI).

## Scenariusze

Scenariusze to zapisane, nazwane zestawy konfiguracji (`folder_danych` + `zrodla`) przechowywane jako osobne pliki JSON w folderze **`scenariusze/`**. Pozwalają przełączać się między różnymi zestawami źródeł (np. inny obszar, inny zestaw tematów) bez ręcznej edycji `zrodla.json`.

- Przy pierwszym uruchomieniu, jeśli folder `scenariusze/` jest pusty, GeoSteam automatycznie tworzy scenariusz `domyslny` na podstawie aktualnej konfiguracji.
- Wczytanie scenariusza nadpisuje bieżący `zrodla.json` jego zawartością.
- Do istniejącego scenariusza można dopisać kolejne źródło (duplikaty — to samo `wfs_url` i te same `warstwy` — są odrzucane).

## Układ współrzędnych

Dane pobierane z WFS są sprowadzane do układu **EPSG:2180** (PL-1992), zgodnie z konwencją stosowaną w zbiorach GUGiK.

## Zobacz też

- [Korzystanie z GUI](Uzycie-GUI)
- [Tryb konsolowy i harmonogram](Tryb-konsolowy-i-harmonogram)
