# Tryb konsolowy i harmonogram

## Tryb konsolowy (`--aktualizuj`)

```bash
python -m geosteam --aktualizuj
```

Uruchamia aktualizację **wszystkich** źródeł zapisanych w `zrodla.json`, wypisując przebieg bezpośrednio w konsoli (bez otwierania GUI). Na końcu zapisuje raport (patrz [Raporty i porównywanie zmian](Raporty-i-porownywanie-zmian)) i aktualizuje `ostatnia_aktualizacja` dla każdego źródła.

Na Windows odpowiada temu skrypt **`aktualizuj.bat`** — wymaga wcześniejszego uruchomienia `uruchom.bat` (musi istnieć `.venv`).

## Automatyczne, cykliczne uruchamianie

Są dwa niezależne sposoby na regularną aktualizację:

### 1. Harmonogram w GUI

W ustawieniach GUI można włączyć harmonogram i podać odstęp w minutach (`co_minut`). Gdy GUI jest otwarte, co minutę sprawdza, czy nadszedł czas kolejnej aktualizacji (`geosteam/harmonogram.py`) i uruchamia ją automatycznie w tle, bez przerywania pracy z oknem. Wymaga to jednak, by aplikacja była cały czas uruchomiona.

Logika terminu kolejnego uruchomienia:
```
następne_uruchomienie = ostatnie_uruchomienie + co_minut
```
Jeśli harmonogram jest włączony, ale jeszcze nigdy nie zadziałał (`ostatnie_uruchomienie = null`), aktualizacja uruchamia się przy najbliższej okazji.

### 2. Harmonogram zadań Windows + `aktualizuj.bat`

Zalecane dla serwerów / maszyn bez stale otwartego GUI:

1. Otwórz **Harmonogram zadań** (Task Scheduler) w Windows.
2. Utwórz nowe zadanie z akcją uruchomienia `aktualizuj.bat` z folderu instalacji GeoSteam.
3. Ustaw wyzwalacz cykliczny (np. codziennie o określonej godzinie).

Taki sposób nie wymaga uruchomionego GUI i działa niezależnie od ustawień harmonogramu w aplikacji.

## Kody zakończenia i błędy

Aktualizacja pojedynczego źródła, które napotka błąd (np. niedostępna usługa WFS), nie przerywa całego procesu — błąd jest zapisywany w raporcie jako `BŁĄD: ...` przy danym źródle/warstwie, a program przechodzi do kolejnego źródła. Całość kończy się sukcesem, dopóki proces nie zostanie przerwany przez użytkownika.

## Zobacz też

- [Konfiguracja źródeł danych](Konfiguracja-zrodel)
- [Raporty i porównywanie zmian](Raporty-i-porownywanie-zmian)
