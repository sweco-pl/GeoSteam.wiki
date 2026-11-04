# GeoSteam — Wiki

**GeoSteam** to desktopowa aplikacja (GUI + tryb konsolowy) do automatycznej aktualizacji warstw danych przestrzennych pobieranych z usług **WFS** wskazanych w **EZiUDP** (Ewidencja Zbiorów i Usług Danych Przestrzennych, GUGiK). Pobrane warstwy są zapisywane i podmieniane w lokalnych plikach **GeoPackage**, a po każdej aktualizacji powstaje raport zmian (co zostało dodane, usunięte i zmienione).

Projekt jest rozwijany jako open source na licencji [GPLv3](https://github.com/sweco-pl/GeoSteam/blob/main/LICENSE).

## Spis treści

- [Instalacja](Instalacja)
- [Konfiguracja źródeł danych](Konfiguracja-zrodel)
- [Korzystanie z GUI](Uzycie-GUI)
- [Tryb konsolowy i harmonogram](Tryb-konsolowy-i-harmonogram)
- [Raporty i porównywanie zmian](Raporty-i-porownywanie-zmian)
- [Budowanie pliku .exe i instalatora .msi](Budowanie-exe-i-instalatora)
- [FAQ i rozwiązywanie problemów](FAQ)

## Szybki start

```bash
git clone https://github.com/sweco-pl/GeoSteam.git
cd GeoSteam
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt

python -m geosteam              # uruchamia GUI
python -m geosteam --aktualizuj # aktualizuje wszystkie skonfigurowane źródła w konsoli
```

Na Windows wystarczy uruchomić `uruchom.bat` (tworzy `.venv` i instaluje zależności) oraz `aktualizuj.bat` (aktualizacja w konsoli, np. z Harmonogramu zadań Windows).

## Architektura pakietu `geosteam`

| Moduł | Odpowiedzialność |
|---|---|
| `gui.py` | Okno aplikacji (Tkinter): wyszukiwanie zbiorów w EZiUDP, zarządzanie źródłami i scenariuszami, uruchamianie aktualizacji, harmonogram |
| `__main__.py` | Punkt wejścia: bez argumentów otwiera GUI, z `--aktualizuj` uruchamia aktualizację w konsoli |
| `eziudp.py` | Klient API EZiUDP (wyszukiwanie zbiorów danych wg rodzaju, TERYT, tematu INSPIRE) |
| `wfs.py` | Obsługa usług WFS: `GetCapabilities` (lista warstw) i `GetFeature` (pobieranie obiektów stronami, układ EPSG:2180) |
| `aktualizacja.py` | Orkiestracja aktualizacji źródeł: pobranie, porównanie, zapis, raport |
| `porownanie.py` | Porównanie obiektów warstwy przed/po pobraniu (bez zmian / zmienione / dodane / usunięte) |
| `magazyn.py` | Konfiguracja źródeł i ustawień, scenariusze, zapis/odczyt warstw w GeoPackage |
| `raport.py` | Generowanie raportów `.txt` i `.xlsx` z podsumowaniem i listą zmian |
| `harmonogram.py` | Wyliczanie terminu kolejnej cyklicznej aktualizacji |

Zobacz też kod źródłowy: [github.com/sweco-pl/GeoSteam](https://github.com/sweco-pl/GeoSteam/tree/main/geosteam).
