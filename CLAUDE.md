# Project Dashboard Widget

Bezrámečkový always-on-top widget na plochu Windows se seznamem projektů ze sledovaných složek, semaforem podle stáří změny a otevřením ve VS Code. Velikost: S.

Doména: python-uv (+ desktop-gui, customtkinter) – obecná pravidla domény jsou ve skillu, tady se neopakují.

## Spuštění a ověření

- Spustit (s konzolí, pro ladění): `uv run main.py`
- Ověřit (rychlá kontrola po změně): `uv run python -c "import gui, scanner, settings_dialog, taskbar, window_style"` a potom jednou ručně spustit okno
- Testy: zatím žádné

## Mapa projektu

- `main.py` – vstupní bod
- `gui.py` – hlavní okno `DashboardWidget`: config, hlavička (zámek, ⚙), drag/resize, vyhledávání, seznam, skenování na pozadí; seznam `ProjectList` a řádek `ProjectRow`
- `scanner.py` – hledání projektů podle markerů a datum poslední změny (bez GUI)
- `settings_dialog.py` – dialog pro správu sledovaných složek
- `taskbar.py`, `window_style.py` – WinAPI úpravy bezrámečkového okna (taskbar, kulaté rohy)
- `add_to_startup.ps1` – zástupce do `shell:startup`
- `config.json` – osobní a negitovaný; šablona je `config.example.json`

## Rozhodnutí a pravidla tohoto projektu

- Název repa `widget_windows_10` je historický, cílem je Windows 11. Na Win10 musí aplikace dál fungovat (bez kulatých rohů).
- **Okno s `overrideredirect` v taskbaru:** Tk `winfo_id()` vrací vnitřní kreslicí okno, skutečný HWND je `GetParent(winfo_id())`. Nastavit `WS_EX_APPWINDOW` (odebrat `WS_EX_TOOLWINDOW`) a potom `withdraw()` + `after(10, deiconify)`, jinak se ikona v taskbaru neobjeví (`taskbar.py`).
- **Kulaté rohy:** `DwmSetWindowAttribute(hwnd, 33, DWMWCP_ROUND)`. Na Win10 volání tiše selže, to je v pořádku (`window_style.py`).
- **Autostart bez VBScriptu:** zástupce `.lnk` míří přímo na `.venv\Scripts\pythonw.exe`, protože Win11 VBScript vypínají.
- **Skenování na pozadí:** vlákno předává výsledek přes polling `after(100, …)`. Příznak `_is_scanning` brání souběžným skenům při opakovaném kliku na obnovení. Vyhledávání má debounce 300 ms (`after_cancel` + `after`).
- Skener používá rekurzivní `os.scandir` místo `os.walk`, protože dává čas změny bez dalšího I/O.
- **Řádky seznamu jsou čisté `tk` widgety** (odchylka od customtkinter): 76 řádků z CTk widgetů se kreslilo asi 2 s a okno zamrzalo, s `tk` asi 0,6 s. Řádky se při hledání jen skrývají a při obnovení aktualizují. Motiv a DPI jim předává `ProjectList` (`_set_appearance_mode`, `_set_scaling`).
