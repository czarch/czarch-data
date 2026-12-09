# **`czarch-data`** – otevřená přepisová vrstva českých archiválií (`CC0-1.0`)

[![Data License: CC0-1.0](https://img.shields.io/badge/Data_License-CC0--1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

Datový repozitář komunity **`czarch`** pro sdílení přepisů **nematričních** českých historických archiválií (**sčítacích operátů, gruntovních knih, katastrálních pramenů, kronik a souvisejících fondů**), automatický výpočet konsenzu (`T0–T4`) a pravidelné vydávání veřejných snapshotů a balíčků **RO-Crate 1.1**.

> **Dělba práce v komunitě („jedno místo pro čtení“):**
> * Přepisy **matrik** (`N`, `O`, `Z`) patří přímo do [`pe-pan/matriky-index`](https://github.com/pe-pan/matriky-index) (`CC BY 4.0`) a navigační body (`T0`) do [`ondrnovy/mapa-matrik`](https://github.com/ondrnovy/mapa-matrik) (`CC0-1.0`) — generuje je příkaz `czarch.py export-upstream --validate`.
> * Tento repozitář **`czarch-data`** (`CC0-1.0`) doplňuje vrstvu o **nematriční archiválie** (`scitani`, `gruntovni`, `katastr`, `kroniky`, `ostatni`) a neduplikuje matriční index.

* **Zdrojový kód nástroje (`czarch.py`, MCP, Korektovna, adaptéry):** https://github.com/czarch/czarch-commons

---

## Adresářová struktura (archiv → typ pramene → lokace)

Data jsou organizována čistě podle archivního pramene – bez dělení na rodokmeny či přispěvatele:

```text
<archiv>/
  <typ>/
    <lokace>/
      <svazek>__<hash>.jsonl
manifest.json
```

* **`<archiv>`:** kanonický kód archivu (`za-opava`, `mza-brno`, `soa-plzen`, `soa-zamrsk`, `amo-ostrava`, `cuzk`, příp. `soa-praha`, `soa-trebon`, `soa-litomerice`, `ahmp`, `nacr`).
* **`<typ>`:** druh nematriční archiválie – `scitani`, `gruntovni`, `katastr`, `kroniky`, `ostatni` (schéma technicky podporuje i `matriky`, které jsou ale podle domluvy v `projects.json` vyřazeny volbou `"excluded_data_repo_types": ["matriky"]`).
* **`<lokace>`:** normalizovaný název obce, farnosti či katastrálního území (např. `dlouhomilov`, `ceske-petrovice`, `nepomuk`, `bustehrad`, `rozna`).
* **`<svazek>__<hash>.jsonl`:** jeden sjednocený JSONL soubor na archivní svazek (`volume`, `landmark` `T0`, `reading`, `verification`). Nezávislost přepisů pro výpočet konsenzu `T2` drží anonymní token `src-<hash>` bez uvedení názvu rodokmenu.

---

## Pravidla dat v tomto repozitáři

1. **Čistá licence `CC0-1.0`:** Veškerá data v repozitáři jsou věnována pod licencí **CC0-1.0** (bez autorskoprávních omezení).
2. **Nulové binární skeny:** Do repozitáře je zakázáno ukládat `.jpg`, `.png`, `.tif`, `.pdf`, `.db` nebo `.zip` soubory. Sdílejí se pouze textové přepisy, normalizované relativní souřadnice `[x0, y0, x1, y1]`, `T0` navigační body a trvalé archivní odkazy (`czarch:...` + permalink).
3. **Privacy Gate (ochrana živých osob):** CI při každém Pull Requestu automaticky kontroluje zákonné lhůty (`N >= 100`, `O >= 75`, `Z >= 30`, sčítání lidu `<= 1921`), zákaz nearchivních zdrojů (`local`, `farni`, `soukrome`) a absenci lokálních cest (`local_preview_path`, `Dropbox`).

---

## Jak přidat přepisy

1. V lokálním `data_local/projects.json` v nástroji `czarch-commons` nastavte své projekty a `"data_repo"` na tento klon repozitáře `czarch-data`.
2. Vygenerujte a zvalidujte archivní strom (`Privacy Gate` + `manifest.json`):
   ```bash
   python -X utf8 czarch.py export-data
   python -X utf8 czarch.py validate-contributions --dir <cesta-k-czarch-data>
   ```
3. Otevřete Pull Request s aktualizovanými soubory v `<archiv>/<typ>/<lokace>/` a `manifest.json`.

---

## Jak si stáhnout nejnovější komunitní paměť

Po každém sloučení PR automatizace přepočítá konsenzus (`T1 -> T2`) a vydá veřejný SQLite snapshot `czarch-public.db.gz`:

```bash
python -X utf8 czarch.py pull
```

Lokální soukromé záznamy a ruční uzávěry soukromí (`privacy_overrides`) zůstanou při stažení zachovány.
