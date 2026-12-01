# Srovnání modelů

> Odkazy B1–B9 vedou na [definici standardu](01-definice-standardu.md).

| Model | Výhody | Nevýhody | Závěr |
| --- | --- | --- | --- |
| **Inmon / 3NF** (T10) | Žádná redundance, entity odpovídají byznysu DPP, explicitní vazby, nízká spotřeba kapacity (CU) | Více JOINů, náročnější úvodní návrh, závislost na nezdokumentované vazbě cestující – uživatel aplikace | **Zvolen.** Vazby ve Fabric SQL jsou čisté, stačí cizí klíče; nejistou vazbu cestující – uživatel aplikace řeší mapovací tabulka (B7). Activity Schema z návrhu T10 se nepoužívá. |
| **Data Vault 2.0** (T11) | Audit, integrace více zdrojů, odolnost vůči novým zdrojům | 10+ tabulek v dotazu, Business Vault s PIT a Bridge tabulkami, ruční loader, vyšší spotřeba CU, riziko nedokončení do 11. 1. | Nepoužit. Hash klíče Data Vaultu se nepoužívají; metadata původu a mapovací tabulky jsou převzaty jako obecná pravidla (B1, B2, B4). |
| **Kimball** (T12) | Nejčitelnější dotazy, konformní dimenze | Celý model je Gold (mimo zadání), náklady na náhradní klíče do milionových faktů, limit kapacity 5 % | Nepoužit, fakta a dimenze patří do Gold. Číselníky, deduplikace při shodě klíče a převod okamžiků na UTC jsou převzaty jako obecná pravidla (B3, B4). |

Společná pravidla T13 (pojmenování, typy, časy, duplicity, DQ, historizace, pseudonymizace) nejsou model; platí pro jakýkoli model a tvoří základ standardu. Mezery v nich viz [zjištění z dat](04-zjisteni-z-dat.md).
