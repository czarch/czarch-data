# Struktura `contributions/` (append-only příspěvky)

Každý přispěvatel má vlastní oddělenou složku:

```text
contributions/
  <prezdivka>/
    manifest.json
    <archiv>__<svazek>__<hash>.jsonl
```

* Soubory `*.jsonl` obsahují na každém řádku jeden záznam typu `volume`, `landmark` (`T0`), `reading` nebo `verification` s poli `"schema": 1`, `"license": "CC0-1.0"` a `"contributor": "<prezdivka>"`.
* Protože každý přispěvatel mění výhradně vlastní podsložku `<prezdivka>/`, nevznikají při souběžné práci více badatelů žádné Git merge konflikty.
* Validaci při každém Pull Requestu zajišťuje `.github/workflows/validate-pr.yml`.
