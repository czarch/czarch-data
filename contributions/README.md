# Struktura `contributions/` (append-only příspěvky podle archivů)

Každý přispěvatel má vlastní oddělenou složku rozdělenou do podsložek podle jednotlivých archivů (`<archive_code>`):

```text
contributions/
  <prezdivka>/
    manifest.json
    <archiv>/
      <svazek>__<hash>.jsonl
```

Např. `contributions/rodokmen-kb/soa-plzen/`, `contributions/rodokmen-kb/soa-praha/`, `contributions/rodokmen-kb/za-opava/`, `contributions/rodokmen-kb/mza-brno/`, `contributions/obec-ceske-petrovice/soa-zamrsk/` apod.

* Soubory `*.jsonl` obsahují na každém řádku jeden záznam typu `volume`, `landmark` (`T0`), `reading` nebo `verification` s poli `"schema": 1`, `"license": "CC0-1.0"` a `"contributor": "<prezdivka>"`.
* Podsložka `<archiv>/` musí vždy odpovídat kódu archivu v `volume_uid` (`czarch:<archiv>:...`).
* Protože každý přispěvatel mění výhradně vlastní podsložku `<prezdivka>/`, nevznikají při souběžné práci více badatelů žádné Git merge konflikty.
* Validaci při každém Pull Requestu zajišťuje `.github/workflows/validate-pr.yml`.
