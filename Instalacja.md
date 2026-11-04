# Instalacja

## Wymagania

- Python 3.11+ (dla wersji z kodu źródłowego)
- Windows 10/11 — dla gotowego pliku `.exe` lub instalatora `.msi`
- Biblioteki z `requirements.txt`: `geopandas`, `pyogrio`, `requests`, `openpyxl`

## Wariant 1: z kodu źródłowego (Windows/Linux/macOS)

```bash
git clone https://github.com/sweco-pl/GeoSteam.git
cd GeoSteam
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Uruchomienie:

```bash
python -m geosteam              # GUI
python -m geosteam --aktualizuj # tryb konsolowy — aktualizacja wszystkich źródeł
```

## Wariant 2: skrypty `.bat` (Windows)

1. Pobierz/sklonuj repozytorium.
2. Uruchom **`uruchom.bat`** — przy pierwszym uruchomieniu tworzy lokalny folder `.venv`, instaluje zależności z `requirements.txt`, a następnie otwiera GUI. Przy kolejnych uruchomieniach tylko odpala GUI.
3. Do cyklicznej aktualizacji w tle (np. z Harmonogramu zadań Windows) użyj **`aktualizuj.bat`** — uruchamia `python -m geosteam --aktualizuj` i wypisuje przebieg w konsoli.

## Wariant 3: gotowy plik `GeoSteam.exe` / instalator `.msi`

Workflow GitHub Actions [`build-windows-exe.yml`](https://github.com/sweco-pl/GeoSteam/blob/main/.github/workflows/build-windows-exe.yml) automatycznie buduje:
- samodzielny folder z `GeoSteam.exe` (PyInstaller, tryb `--onedir --windowed`),
- instalator `GeoSteam-Setup-*.msi` (WiX Toolset).

Artefakty znajdziesz w zakładce **Actions** wybranego przebiegu workflow (artifact `GeoSteam-windows` i `GeoSteam-installer-msi`), ewentualnie w sekcji [Releases](https://github.com/sweco-pl/GeoSteam/releases), jeśli zostały tam opublikowane.

Po rozpakowaniu/instalacji obok `GeoSteam.exe` powstają przy pierwszym uruchomieniu:
- `zrodla.json` — konfiguracja źródeł (kopiowana z domyślnej wbudowanej w program),
- folder `dane/` — pliki GeoPackage z pobranymi warstwami,
- folder `raporty/` — raporty z każdej aktualizacji.

Szczegóły budowania opisane są na stronie [Budowanie pliku .exe i instalatora .msi](Budowanie-exe-i-instalatora).

## Następny krok

Przejdź do [Konfiguracji źródeł danych](Konfiguracja-zrodel), aby wskazać usługi WFS i warstwy do aktualizowania.
