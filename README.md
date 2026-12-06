# **`czarch-data`** – otevřená přepisová vrstva českých archiválií (`CC0-1.0`)

[![Data License: CC0-1.0](https://img.shields.io/badge/Data_License-CC0--1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

Datový repozitář komunity **`czarch`** pro průběžný sběr přepisů českých historických matrik, gruntovních knih a sčítacích operátů, automatický výpočet konsenzu (`T0–T4`) a pravidelné vydávání veřejných snapshotů a balíčků **RO-Crate 1.1**.

* **Zdrojový kód nástroje (`czarch.py`, MCP, Korektovna, adaptéry):** https://github.com/czarch/czarch-commons

---

## Pravidla dat v tomto repozitáři

1. **Čistá licence `CC0-1.0`:** Veškerá data přijímaná přes `contributions/` jsou věnována pod licencí **CC0-1.0** (bez autorskoprávních omezení).
2. **Nulové binární skeny:** Do repozitáře je zakázáno ukládat `.jpg`, `.png`, `.tif`, `.pdf`, `.db` nebo `.zip` soubory. Sdílejí se pouze textové přepisy, normalizované relativní souřadnice `[x0, y0, x1, y1]`, `T0` navigační body a trvalé archivní odkazy (`czarch:...` + permalink).
3. **Privacy Gate (ochrana živých osob):** CI při každém Pull Requestu automaticky kontroluje zákonné lhůty (`N >= 100`, `O >= 75`, `Z >= 30`, sčítání lidu `<= 1921`), zákaz nearchivních zdrojů (`local`, `farni`, `soukrome`) a absenci lokálních cest (`local_preview_path`, `Dropbox`).

---

## Jak přidat vlastní přepisy (3 kroky bez merge konfliktů)

Každý přispěvatel zapisuje výhradně do své podsložky [`contributions/`](contributions/README.md), uvnitř dále rozdělené podle jednotlivých archivů (`za-opava/`, `mza-brno/`, `soa-plzen/`, `soa-praha/`, `soa-zamrsk/` aj.):

1. V lokálním `data_local/projects.json` nastavte své projekty a `"data_repo"` na tento klon repozitáře `czarch-data`.
2. Spusťte export a validaci `Privacy Gate`:
   ```bash
   python -X utf8 czarch.py export-data
   # případně pro jediného přispěvatele:
   python -X utf8 czarch.py contribute --contributor moje-prezdivka --out <cesta-k-czarch-data>/contributions
   python -X utf8 czarch.py validate-contributions --dir <cesta-k-czarch-data>/contributions
   ```
3. Otevřete Pull Request pouze se složkou `contributions/moje-prezdivka/`.

---

## Jak si stáhnout nejnovější komunitní paměť

Po každém sloučení PR automatizace přepočítá konsenzus (`T1 -> T2` napříč projekty) a vydá veřejný SQLite snapshot `czarch-public.db.gz`:

```bash
python -X utf8 czarch.py pull
```

Lokální soukromé záznamy a ruční uzávěry soukromí (`privacy_overrides`) zůstanou při stažení zachovány.
