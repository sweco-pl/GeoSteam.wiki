# FAQ i rozwiązywanie problemów

### `uruchom.bat` kończy się błędem „Nie znaleziono Pythona 3”

Zainstaluj Pythona ze strony [python.org](https://www.python.org/downloads/) i podczas instalacji zaznacz opcję **„Add python.exe to PATH”**. Następnie uruchom `uruchom.bat` ponownie.

### `aktualizuj.bat` wypisuje „Najpierw uruchom uruchom.bat”

`aktualizuj.bat` wymaga istniejącego środowiska `.venv` z zainstalowanymi zależnościami. Uruchom najpierw `uruchom.bat` (tworzy `.venv` i instaluje biblioteki, otwiera też GUI), a dopiero potem `aktualizuj.bat`.

### Status warstwy to `PUSTA: brak obiektów`

Usługa WFS zwróciła odpowiedź bez żadnych obiektów. GeoSteam **celowo nie nadpisuje** w takim przypadku istniejącej warstwy (traktuje to jako prawdopodobną chwilową awarię/błąd po stronie usługi), więc poprzednia wersja danych jest bezpieczna. Sprawdź ręcznie, czy usługa WFS działa poprawnie (np. w przeglądarce, dodając `?service=WFS&request=GetCapabilities` do adresu).

### Status `BŁĄD: brak warstwy w usłudze`

Nazwa warstwy w `zrodla.json` (pole `warstwy`) nie zgadza się z nazwą zwracaną przez `GetCapabilities` tej usługi (np. zmienił się prefiks, usługa usunęła warstwę). Zweryfikuj aktualną listę warstw w GUI (wybór usługi WFS pokazuje bieżące nazwy) i popraw konfigurację.

### Błąd certyfikatu SSL przy pobieraniu

Część publicznych usług WFS ma niepełny łańcuch certyfikatów. GeoSteam automatycznie ponawia żądanie bez weryfikacji SSL i loguje ostrzeżenie `[UWAGA] Błąd certyfikatu SSL, ponawiam bez weryfikacji`. To zachowanie jest celowe i nie przerywa aktualizacji pozostałych warstw/źródeł.

### Dlaczego obiekt trafił na listę „dodane” i „usunięte” zamiast „zmieniony”?

Zwykle dlatego, że zmieniła się zarówno geometria, jak i identyfikator/atrybuty na tyle mocno, że mechanizm porównania (`geosteam/porownanie.py`) nie rozpoznał tego jako tego samego obiektu. Jeśli dodany i usunięty obiekt leżą bardzo blisko siebie (do 1 metra w EPSG:2180), w kolumnie „Diagnoza” raportu Excel pojawi się sugestia, że to prawdopodobnie ta sama lokalizacja z nieznacznie przeliczoną geometrią (np. reprojekcja po stronie serwera źródłowego).

### Jak zachować historię poprzednich wersji warstwy zamiast je nadpisywać?

Włącz **wersjonowanie danych** w ustawieniach GUI. Przy wykrytych zmianach poprzednia wersja warstwy zostanie zachowana w tym samym GeoPackage pod nazwą `<warstwa>__<data>_<godzina>` zamiast zostać nadpisana.

### Jak zautomatyzować regularne pobieranie bez trzymania GUI otwartego?

Użyj Harmonogramu zadań Windows z akcją uruchamiającą `aktualizuj.bat` (patrz [Tryb konsolowy i harmonogram](Tryb-konsolowy-i-harmonogram)) — nie wymaga to uruchomionego okna GUI.

### Build `.exe`/`.msi` nie powiódł się lokalnie

Upewnij się, że:
- masz zainstalowany Python 3 dostępny jako `py -3` (lub `python`, jeśli brak launchera `py`),
- masz połączenie z internetem (pobieranie zależności i PyInstaller),
- budujesz z czystego `.venv-build` — w razie problemów usuń folder `.venv-build` i uruchom `build_exe.bat` ponownie.

Jeśli problem występuje tylko lokalnie, porównaj wynik z przebiegiem workflow `build-windows-exe.yml` w zakładce **Actions** repozytorium — tam build uruchamiany jest na czystym środowisku `windows-latest`.

### Gdzie zgłosić błąd lub zaproponować zmianę?

Przez [Issues](https://github.com/sweco-pl/GeoSteam/issues) lub Pull Request w repozytorium [sweco-pl/GeoSteam](https://github.com/sweco-pl/GeoSteam).
