# Zjištění z dat

> Odkazy B1–B9 vedou na [definici standardu](01-definice-standardu.md).

## Zjištění k návrhům týmů

| Návrh | Tvrzení | Zjištění v Bronze | Řešení |
| --- | --- | --- | --- |
| T10 | Bronze má `_source`, `_ingested_at`, `_run_id` | Jen `_loaded_at` | Povinné technické sloupce (B2); u Fabric SQL se odvodí z `_loaded_at` |
| T11 | Platba a pohledávka 1:N, záložní párování přes `VARIABLE_SYMBOL` | Max. jedna platba na pohledávku; `VARIABLE_SYMBOL` vyplněn u 976 z 4 582, s `RECEIVABLE_ID` se neshoduje nikdy | Vazba přes `receivable_sk`; `VARIABLE_SYMBOL` se nepoužívá |
| T12 | V CESTUJICI jsou duplicitní osoby | `PERSON_SK` i `PERSON_CRM_ID` unikátní (61 964); 3 dvojice se shodným jménem a datem narození jsou různé osoby | Klíč osoby je `person_sk` |
| T13 | `passenger_key` z jména a data narození | 3 kolize z 61 964 osob | `passenger_key` se odvozuje z `person_sk`; jméno a datum narození se používají jen v párování (B7) |
| T13 | Chybí složení data a času a převod `datetime2` | `INSPECTION_TIME` je v Bronze text bez data, v Silver týmu 09 `datetime2` s datem 1970-01-01; `PAYMENT_TIMESTAMP` v Silver týmu 09 není převeden | Pravidla B3 |
| T13 | Seznam osobních tabulek | `PODNET_CESTUJICIHO` má jméno, příjmení a e-mail u všech 809 řádků | Zahrnuto v B7 |
| T13 | Zobecnění adresy ztratí cizince | `PERSON_REGISTRATION` je země adresy osoby | Zachovává se jako `registration_country` |

## Ověřená fakta o datech

Ověřeno čtecími dotazy nad Bronze týmu 09; zdrojové databáze dotčeny nebyly.

| Oblast | Zjištění |
| --- | --- |
| Vazby | 9 kontrol, vždy 0 osiřelých záznamů |
| Klíče | 7 byznys klíčů, všechny unikátní |
| Pohledávky | Původní částka vždy 2 000 Kč; k úhradě 1 200 Kč (3 606 pohledávek), 2 000 Kč (675), 1 500 Kč (673), 0 Kč (46); sleva do 15 dnů a splatnost 30 dnů u všech 5 000 |
| Data narození | 2 019 osob narozených 1900–1929, z toho 1 082 narozených do roku 1915 včetně |
| Čas ve Fabric SQL | Místní čas Prahy, ověřeno na časech kontrol: vrchol v 17 h v létě i v zimě, ranní vrchol 8 h v létě a 7–8 h v zimě. Stejný předpoklad platí pro ostatní sloupce `datetime2` |
| Volný text podnětů | 0 e-mailů, 0 telefonů, 0 příjmení v 809 textech |
| Silver týmu 09 | Počty řádků shodné s Bronze, `_dq_issues` prázdné, čas bez převodu do UTC, osobní údaje nepseudonymizovány |
| Azure SQL | Tabulky nejsou v Bronze; časová zóna a sloupce `APP_USER` se ověří po načtení (B9) |
