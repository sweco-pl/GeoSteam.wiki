# Budowanie pliku .exe i instalatora .msi

GeoSteam może zostać spakowany do samodzielnego pliku `GeoSteam.exe` (PyInstaller) oraz instalatora `.msi` (WiX Toolset), niewymagających zainstalowanego Pythona u użytkownika końcowego.

## Lokalnie, na Windows (`build_exe.bat`)

```bat
build_exe.bat
```

Skrypt:
1. Tworzy osobne środowisko budowania `.venv-build` (oddzielone od `.venv` używanego do uruchamiania aplikacji — **to środowisko nie powinno trafiać do repozytorium**, jest zignorowane w `.gitignore`).
2. Instaluje zależności z `requirements.txt` oraz `pyinstaller`.
3. Uruchamia PyInstaller w trybie `--onedir --windowed`, z ikoną (`ikona.ico`), metadanymi wersji (`wersja_info.txt`) i dołączeniem danych binarnych wymaganych przez `pyogrio`, `pyproj`, `shapely`.
4. Wynik: `dist\GeoSteam\GeoSteam.exe` — cały folder `dist\GeoSteam\` można skopiować w dowolne miejsce; obok `.exe` powstaną przy pierwszym uruchomieniu `zrodla.json`, `dane\` i `raporty\`.

Specyfikacja builda znajduje się też w pliku `GeoSteam.spec` (alternatywny sposób uruchomienia: `pyinstaller GeoSteam.spec`).

## Automatycznie, przez GitHub Actions

Workflow [`.github/workflows/build-windows-exe.yml`](https://github.com/sweco-pl/GeoSteam/blob/main/.github/workflows/build-windows-exe.yml) uruchamia się na `push`/`pull_request` do `main` oraz ręcznie (`workflow_dispatch`), na runnerze `windows-latest`:

1. Instaluje zależności i PyInstaller.
2. Buduje `GeoSteam.exe` tą samą komendą co `build_exe.bat`.
3. **Test dymny**: kopiuje zbudowany folder do katalogu tymczasowego, podmienia `zrodla.json` na testowe źródło (warstwa granic województw z usługi PRG), uruchamia `GeoSteam.exe --aktualizuj` i sprawdza, że:
   - proces zakończył się kodem `0` i nie zapisał pliku `blad.txt`,
   - powstał plik GeoPackage z oczekiwaną liczbą obiektów (16 województw) i układem `EPSG:2180`.
4. Publikuje artefakt **`GeoSteam-windows`** (folder z `.exe`).
5. Instaluje WiX Toolset **5.0.2** (świadomie przypięta wersja — WiX 7+ wymaga opłaty „Open Source Maintenance Fee” dla firm o rocznym przychodzie powyżej 10 000 USD) i buduje instalator na podstawie `installer/Package.wxs`.
6. Publikuje artefakt **`GeoSteam-installer-msi`** (`GeoSteam-Setup-<wersja>.msi`, wersja = `1.0.<numer_przebiegu>`).

Artefakty pobierzesz z zakładki **Actions** → wybrany przebieg workflow → sekcja *Artifacts*.

## Pliki związane z buildem

| Plik | Rola |
|---|---|
| `geosteam_start.py` | Punkt wejścia używany przez PyInstaller (opakowuje `geosteam.__main__`). |
| `GeoSteam.spec` | Specyfikacja PyInstaller (alternatywa dla flag w `build_exe.bat`). |
| `ikona.ico` / `bitmapa.svg` | Ikona aplikacji / grafika. |
| `wersja_info.txt` | Metadane wersji wbudowywane w plik `.exe` (Windows "Właściwości → Szczegóły"). |
| `installer/Package.wxs` | Definicja instalatora WiX. |
| `installer/License.rtf` | Treść licencji pokazywana w instalatorze. |
| `installer/build_installer.bat` | Lokalny skrypt budowania samego instalatora (gdy folder `dist\GeoSteam` już istnieje). |

## Zobacz też

- [Instalacja](Instalacja)
- [FAQ i rozwiązywanie problemów](FAQ)
