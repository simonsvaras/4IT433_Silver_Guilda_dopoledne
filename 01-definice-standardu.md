# Vrstva Silver – definice standardu

## B1. Rozsah a model

1.  Silver je čištěná, typově správná, deduplikovaná a propojená vrstva. Analytik z ní odpoví na otázku DPP jedním čitelným dotazem.
2.  Silver MUSÍ obsahovat čištěné entity ve 3NF. Zdroje Fabric SQL jsou již normalizované, proto vzniká jedna tabulka na zdrojovou tabulku; nenormalizované zdroje (API, GTFS) se rozdělí do 3NF. Fakta a dimenze (dimenzionální model) jsou Gold a do Silver nepatří.
3.  Každý řádek má povinné technické sloupce (B2), mimo jiné metadata původu `_source`, `_run_id`, `_ingested_at`. Identity z různých zdrojů se propojují mapovacími tabulkami `silver_map_*` s uvedením metody a stavu shody (`match_method`, `match_status`).
4.  Číselníky `silver_ref_*` sjednocují hodnoty (druh dopravy, linka, stav, prodejní kanál). Příklad: kanál `app` a `mobile_app` je `APP`.
5.  Append-only platí pro Bronze: obsah řádků se nemění. Silver se plní podle B4 a MUSÍ být možné kdykoli celý přepočítat z Bronze.
6.  Hashování probíhá výhradně v Silver; Bronze žádné hashe neobsahuje. Hashují se:
    - pseudonymizované klíče `passenger_key`, `email_key`, `phone_key`, `document_key`: HMAC-SHA256 z hodnoty identity (`person_sk` pro osobu, e-mail, telefon, číslo dokladu), viz B7;
    - obsah řádku (SHA-256 nad obchodními sloupci bez technických sloupců s prefixem `_`, počítá se po pseudonymizaci): slouží k rozhodnutí při shodě klíče (B4) a k detekci změny u SCD2 (B6).

    Zdrojové klíče `_sk` a `_id` se nehashují a zachovávají se beze změny (B4). `person_sk` a `person_crm_id` jsou interní identifikátory (B7).

7.  Transformace běží v Python notebooku bez Sparku (polars nebo duckdb, deltalake). Denní spotřeba týmu nesmí překročit 5 % kapacity.

## B2. Pojmenování

Názvy MUSÍ být psány malými písmeny, ve snake_case, bez diakritiky, s prefixem vrstvy. Tabulka odvozená ze zdrojové tabulky zachová název zdroje.

| Objekt | Pravidlo | Příklad |
| --- | --- | --- |
| Tabulka ze zdrojové entity | `silver_<název zdrojové tabulky>` | `silver_prepravni_kontrola` |
| Historizovaná tabulka (SCD2) | suffix `_hist` | `silver_gtfs_route_hist` |
| Denní snímek | suffix `_snap` | `silver_rt_vehicle_position_snap` |
| Číselník | `silver_ref_<název>` | `silver_ref_sales_channel` |
| Mapování mezi zdroji | `silver_map_<zdroj>_to_<cíl>` | `silver_map_internal_stop_to_gtfs_stop` |
| Metadatová tabulka | `meta_<název>` | `meta_dq_rule` |
| Sloupec převzatý ze zdroje | název zdroje malými písmeny, beze změny | `inspection_case_sk`, `payment_amount` |
| Technický identifikátor ze zdroje | suffix `_sk` | `receivable_sk` |
| Byznys identifikátor ze zdroje | suffix `_id`; `_sk` i `_id` se zachovají oba | `receivable_id` |
| Pseudonymizovaný klíč | suffix `_key` | `passenger_key`, `email_key` |
| Okamžik v UTC | suffix `_at`; převedený sloupec ze zdroje se ukládá pod názvem s `_at` | `inspected_at`, `payment_at` |
| Místní (pražské) datum a hodina odvozené z okamžiku | suffix `_local_date`, `_local_hour` | `inspected_local_date` |
| Kalendářní datum bez času | suffix `_date` | `due_date` |
| Čas jako počet sekund od začátku provozního dne | suffix `_sec` | `departure_time_sec` |
| Odvozená částka | suffix `_amount` | `surcharge_paid_amount` |
| Příznak (boolean) | prefix `is_` | `is_outside_validity` |
| Původní hodnota před mapováním | suffix `_raw` | `channel_raw` |
| Technický sloupec | prefix `_` | `_source`, `_run_id`, `_ingested_at` |

Suffixy `_at`, `_date`, `_amount` a prefix `is_` se používají pro nové a odvozené sloupce. Sloupce převzaté ze zdroje se nepřejmenovávají; výjimkou jsou okamžiky převedené do UTC (B3), které dostanou suffix `_at`. Původní hodnota okamžiku zůstává v Bronze; do Silver se ukládá jen u zdrojů s neověřenou zónou (B3).

Povinné technické sloupce každé Silver tabulky:

| Sloupec | Obsah |
| --- | --- |
| `_source` | název zdroje |
| `_run_id` | běh, který řádek načetl do Bronze (v tabulkách `meta_dq_*` je `_silver_run_id` běh transformace Silver) |
| `_ingested_at` | čas načtení do Bronze v UTC |
| `_dq_issues` | kódy porušených DQ pravidel oddělené středníkem; prázdné = bez nálezu |

Historizované tabulky mají navíc `_valid_from`, `_valid_to`, `_is_current`.

## B3. Datové typy, časy a formáty

Okamžiky se ukládají v UTC, kalendářní data v místním pražském kalendáři. Srovnání s kalendářním dnem (svátky, víkendy, lhůty splatnosti, platnost revizora) se dělá nad místním datem.

1.  Okamžik MUSÍ být `datetime2` v UTC. Zdroj bez časové zóny se před uložením převede podle zóny zdroje (tabulka níže).
2.  U okamžiku, který se seskupuje podle dne nebo hodiny (kontrola, platba, prodej, událost), se vedle sloupce `_at` ukládá `_local_date` a `_local_hour` (např. `payment_at`, `payment_local_date`, `payment_local_hour`).
3.  Sloupce typu `date` (`issue_date`, `due_date`, `action_date`) se nepřevádějí; zůstávají místním datem.
4.  Okamžik rozdělený ve zdroji na datum a čas (`inspection_date` typu date a `inspection_time` text HH:MM:SS) se složí do jednoho místního času a převede do UTC. Čas bez data (např. 1970-01-01 07:12:00) je chyba.
5.  Částky mají typ `decimal(18,2)` a uvádí se měna. Pokud zdroj měnu neuvádí, platí CZK a zapíše se do datového slovníku.
6.  Texty: trim; prázdný řetězec je NULL. Kódy (stav, kanál, druh dopravy) se sjednocují přes `silver_ref_*`. Výjimka: NULL ve sloupci `document_type` se mapuje na `NONE` (B4); u ostatních sloupců se NULL do číselníku nemapuje.
7.  Boolean: A, Y, 1, true = true; N, 0, false = false; jiná hodnota = NULL a DQ varování.
8.  Data mimo rozsah:
    - datum narození v budoucnosti nebo před 1900-01-01 se nahradí NULL (v Silver `birth_year` = NULL) a vznikne varování `birthdate_out_of_range`; okamžik události (kontrola, platba, prodej) v budoucnosti se u nepovinného sloupce nahradí NULL a vznikne DQ varování. Budoucí data, která budoucí být mohou (konec platnosti, `due_date`, `valid_to`), se neomezují;
    - datum narození, ze kterého k datu běhu plyne věk nad 110 let, zůstává beze změny a vznikne varování `birthdate_implausible`. Kontrola běží nad hodnotou z Bronze, protože Silver ukládá jen `birth_year`.
9.  GTFS čas přes 24:00 (např. 25:10:00) se ukládá jako provozní datum a počet sekund (`_sec`). Převod na okamžik se počítá od poledne provozního dne v místním čase minus 12 hodin.
10. Sloupec `_loaded_at` z Bronze (text ISO 8601 v UTC) se převádí na `datetime2`.

Časové zóny zdrojů:

| Zdroj | Zóna | Pravidlo |
| --- | --- | --- |
| Fabric SQL (přepravní kontrola, péče o cestující) | Europe/Prague včetně letního času, bez označení zóny | Převést z Europe/Prague do UTC u všech sloupců `datetime2` (např. `CREATED_AT`, `PAYMENT_TIMESTAMP`, `SUBMITTED_AT`) |
| Azure SQL (prodej, aplikace) | Parametr `source_timezone` v `meta_source_config` | Do ověření se čas ukládá i v původní podobě (`_raw`) a UTC sloupec nese příznak `_tz_verified = false`. Ověření viz B9 |
| API se známým posunem | Podle odpovědi | Převést na UTC |
| API, kde zónu určuje požadavek (Open-Meteo) | Podle parametru požadavku | Převést na UTC a evidovat použitou zónu |
| GTFS | Místní pražský provozní den | Pravidlo 9 v B3 |

Metadatová tabulka `meta_source_config` obsahuje pro každý zdroj sloupce `source`, `source_timezone` a `tz_verified`.

**Přechod letního a zimního času:**

- Letní čas: hodina, která neexistuje (02:00 až 02:59 v poslední neděli v březnu), je vada dat. Vznikne DQ varování a hodnota se převede knihovním posunem o hodinu vpřed.
- Zimní čas: u opakované hodiny se použije první výskyt (UTC+2) a vznikne DQ varování.

## B4. Čištění, deduplikace a číselníky

Chybějící hodnoty se nedoplňují odhadem. Každá oprava MUSÍ být pojmenovaným DQ pravidlem s kódem v `meta_dq_rule`.

1.  **Zrnitost.** Klíč Silver tabulky odpovídá její zrnitosti. U historizovaných entit je to entita a období platnosti, u snímků entita a datum snímku. Řádky lišící se v klíči nejsou duplicity.
2.  **Zápis.** Silver se plní MERGE podle klíče. Příklad: prodej 4711 přijde nejdřív jako PAID, později s novějším `UPDATED_AT` jako CANCELLED; platí CANCELLED. Tabulky bez MERGE (jednorázové načtení Fabric SQL) se sestaví jednou z Bronze.
3.  **Shoda klíče a času verze.** Mají-li dva řádky stejný klíč a stejný `UPDATED_AT`, nebo tabulka sloupec verze nemá (celá sada Fabric SQL má jen `CREATED_AT`), rozhoduje v tomto pořadí:
    1.  pozdější `_ingested_at` (u Fabric SQL se tento krok přeskakuje, protože všechny řádky mají stejný `_ingested_at`),
    2.  pokročilejší stav podle `sort_order` v `silver_ref_*` (např. CANCELLED před PAID),
    3.  nejmenší hash obsahu řádku.

    Plně shodné řádky se sloučí. K ostatním vznikne DQ varování k ruční revizi.

4.  **Zdrojové klíče** se nepřepisují; `_sk` i `_id` se uloží oba beze změny. Identifikátory napříč zdroji (včetně GTFS ID) se ukládají jako text, s trim a beze změny velikosti písmen.
5.  **Číselníky.** Sjednocují se druh dopravy, linky, stavy, kanály a typy dokladu. Číselník `silver_ref_*` má sloupce `code`, `name`, `sort_order`. Původní hodnota zůstává v `_raw`. Příklad: kanál `mobile_app` i `App` je `APP`, původní hodnota je v `channel_raw`; typ dokladu `NONE` a prázdná hodnota (NULL) znamenají „bez dokladu” a mapují se na `NONE`. Svátky jsou v číselníku `silver_ref_holiday`.
6.  **Mapování mezi zdroji** (zastávky na GTFS, cestující na uživatele aplikace): `silver_map_*` má `match_status` (`matched`, `ambiguous`, `unmatched`), `match_method` a zdrojový i cílový klíč. Při dvou a více kandidátech je stav `ambiguous`. Zastávky se na GTFS mapují podle společného ID; není-li, podle normalizovaného názvu a vzdálenosti souřadnic do prahu uloženého v `meta_dq_rule`; ostatní zůstávají `unmatched`.
7.  **Chybějící nadřazený záznam** (pohledávka ke kontrole, která v Silver není): řádek zůstává, DQ varování `orphan_fk`.

## B5. Kvalita dat a karanténa

DQ pravidla jsou řádky v tabulce, ne kód v notebooku. Notebook je při každém běhu vyhodnotí a výsledek zapíše; z něj vzniká DQ report.

| Tabulka | Obsah |
| --- | --- |
| `meta_dq_rule` | `rule_id`, tabulka, sloupec, popis, závažnost (varování nebo karanténa), výraz nebo práh, akce, aktivní |
| `meta_dq_result` | `_silver_run_id`, `rule_id`, počet zkontrolovaných řádků, počet selhání, čas vyhodnocení |
| `meta_dq_quarantine` | zdrojová tabulka, klíč řádku, `rule_id`, `_silver_run_id`, důvod, obsah řádku |

`meta_dq_quarantine` může obsahovat osobní údaje; přístup je omezen stejně jako k Bronze (B7).

Reakce podle situace:

| Situace | Reakce |
| --- | --- |
| Zcela nepoužitelný záznam (kontrola bez ID) | Do Silver nejde; karanténa |
| Nepřevoditelná povinná hodnota (platba s textem „abc” místo částky) | Do Silver nejde; karanténa |
| Vadná nebo nereálná nepovinná hodnota | Řádek je v Silver, hodnota je NULL, DQ varování |
| Záznam v rozporu s platností (kontrola od revizora mimo jeho období platnosti) | Řádek zůstává s `is_outside_validity = true` (otázka 7) |
| Odkaz na neexistující nadřazený záznam | Řádek zůstává, `orphan_fk` |
| Neznámá hodnota číselníku | Řádek zůstává, kód je NULL, původní hodnota v `_raw`, DQ varování |
| Nejednoznačný nebo neexistující místní čas při přechodu času | Řádek zůstává, převod podle B3, DQ varování |
| Anomálie objemu (např. 300 prodejů za den místo obvyklých 30 000; práh v `meta_dq_rule`) | Zápis do Silver se neprovede; DataOps / Governance dostane upozornění z pipeline (Teams nebo Outlook); načítání do Bronze pokračuje |

Minimální sada pravidel pro každou Silver tabulku: unikátnost klíče, povinné sloupce nejsou NULL, hodnoty číselníků jsou známé, data jsou v rozumném rozsahu, odkazy na nadřazené záznamy existují, počet řádků odpovídá očekávání.

Úplné denní sběry z API se vykazují jako podíl úspěšných stažení za den z logu stažení (log obsahuje i neúspěšné pokusy).

Kódy DQ pravidel definované tímto standardem:

| Kód | Podmínka | Reakce |
| --- | --- | --- |
| `orphan_fk` | Odkaz na neexistující nadřazený záznam | Varování |
| `surcharge_due_zero` | `SURCHARGE_DUE` = 0 | Varování |
| `birthdate_implausible` | Věk nad 110 let | Varování, hodnota se nemění |
| `birthdate_out_of_range` | Datum narození v budoucnosti nebo před 1900-01-01 | Varování, `birth_year` = NULL |
| `dup_tiebreak` | Shoda klíče a času verze, rozhodnuto pravidlem B4, bod 3 | Varování k revizi |
| `dst_nonexistent_hour` | Neexistující místní čas při přechodu na letní čas | Varování |
| `dst_repeated_hour` | Opakovaná hodina při přechodu na zimní čas | Varování |
| `free_text_pii` | E-mail, telefon nebo příjmení ve volném textu | Maskování, nález v karanténě |
| `ref_unknown` | Neznámá hodnota číselníku | Varování |
| `volume_anomaly` | Objem pod prahem | Zápis do Silver se neprovede |
| `bool_unknown` | Boolean hodnota mimo A, Y, 1, true, N, 0, false | Varování, hodnota NULL |
| `hist_overlap` | Překrývající se období nebo konec platnosti před začátkem v `_hist` | Varování |
| `key_incomplete` | Chybí vstup pro pseudonymizovaný klíč | Varování, klíč NULL |
| `time_no_date` | Čas bez data (např. 1970-01-01 07:12:00) | Řádek se opraví složením data a času podle B3, jinak varování |

## B6. Historizace

Historie se uchovává jen u dat, která se mění a kterou potřebuje některá otázka DPP. Jinak se ukládá aktuální stav.

| Data | Způsob | Poznámka |
| --- | --- | --- |
| Linky, dopravci, zastávky (GTFS, seznam zastávek PID) | SCD2: `_valid_from`, `_valid_to`, `_is_current`, tabulka `_hist` | Platnost verze se odvozuje z data snímku, které Bronze ukládá |
| Uživatelé aplikace, texty mimořádností | SCD2 | Změna se pozná porovnáním hash obsahu řádku |
| Polohy vozidel, odjezdy | Denní snímek `_snap`, jeden řádek na vozidlo a snímek | Bez duplicit při opakovaném zpracování |
| Tabulky z Fabric SQL (načítá se jednou) | Jednorázově z Bronze, bez MERGE a SCD2 | Průběh pohledávky se skládá z datovaných událostí (vznik, platba, kroky vymáhání), ne ze sloupce stavu |
| Revizoři | Období platnosti `valid_from`, `valid_to` převzaté ze zdroje | Prázdné `valid_to` = platí dosud; kontrola je mimo platnost, pokud k jejímu místnímu datu neexistuje platné období |
| Cestující | Jen aktuální stav | Zdroj má jednu verzi |
| Azure SQL (prodeje, aplikace) | Bronze ukládá všechny verze řádků; Silver bere poslední verzi podle `UPDATED_AT` (předpokládaný sloupec, ověří se po načtení, B9) | SCD2 jen kde ho otázka potřebuje; velké tabulky (`APP_EVENT`, `TICKET_SALE`) se nehistorizují |

Klíč `silver_*_hist` je entita a začátek platnosti. Překrývající se období a konec platnosti před začátkem jsou DQ varování. Příklad: linku 170 od 1. 12. převezme jiný dopravce; vznikne nová verze a kontrola z listopadu zůstane spojená s původním dopravcem.

Smazání řádků v Azure SQL se nezachycuje (storna jsou změna přes `UPDATED_AT`, ne smazání). Snímek klíčů nebo CDC je vzhledem k limitu kapacity drahý.

## B7. Pseudonymizace a ochrana osobních údajů

Silver NESMÍ obsahovat nepseudonymizované osobní údaje. Výjimkou je `meta_dq_quarantine` (B5), k níž platí stejný omezený přístup jako k Bronze. Původní hodnoty zůstávají jen v Bronze; role analytika k jeho tabulkám s osobními údaji nemá přístup (OneLake security). S osobními údaji se nakládá jako se skutečnými, i když jsou data syntetická.

| Tabulka | Osobní sloupce | Náhrada v Silver |
| --- | --- | --- |
| `CESTUJICI` | jméno, příjmení, celé jméno, datum narození, adresa, `DOCUMENT_ID` | `passenger_key`, `birth_year`, `city_district`, `document_key` |
| `PODNET_CESTUJICIHO` | `FIRST_NAME`, `LAST_NAME`, `CONTACT_EMAIL`, `SUBMISSION_TEXT` (volný text) | `email_key`; v textu se e-maily, telefony a jména nahradí `[skryto]` |
| `APP_USER` | e-mail, telefon, jméno (do ověření sloupců po načtení do Bronze platí všechny jako osobní) | `email_key`, `phone_key` |

Pravidla:

1.  Pseudonym je klíčovaný hash (HMAC-SHA256). Tajný klíč leží v Azure Key Vault nebo ve Fabric connections, nikdy v kódu ani v Gitu, a nemění se. Stejný vstup dává vždy stejný výstup.
2.  Každý typ identity má vlastní klíč (`email_key`, `phone_key`, `document_key`, `passenger_key`). Klíč se nepočítá z neúplných vstupů; chybí-li některý, je NULL a vznikne DQ varování.
3.  `passenger_key` v `CESTUJICI` se odvozuje z `person_sk` (HMAC). `person_sk` a `person_crm_id` jsou interní identifikátory, zůstávají v Silver a nejsou osobním údajem; `passenger_key` slouží jako pseudonymní klíč osoby pro propojení napříč zdroji. Jméno a datum narození se nepoužívají jako klíč osoby uvnitř Fabric SQL.
4.  Propojení `CESTUJICI` a `APP_USER`:
    - `CESTUJICI` nemá e-mail ani telefon;
    - párování probíhá v transformaci nad hodnotami z Bronze před pseudonymizací; do `silver_map_passenger_to_app_user` se ukládají jen klíče, `match_method` a `match_status`;
    - pořadí metod: 1. společné ID (`person_crm_id`, pokud ho `APP_USER` obsahuje); 2. normalizované jméno, příjmení a celé datum narození;
    - normalizace: velká písmena, bez diakritiky, trim, jedna mezera mezi slovy;
    - shoda s více kandidáty = `ambiguous`; žádná shoda = `unmatched`.
5.  Zobecnění: datum narození na rok (`birth_year`), adresa na městskou část (`city_district`). `PERSON_REGISTRATION` je země adresy osoby; zachovává se jako `registration_country`. Typ dokladu `document_type` zůstává.
6.  Správa klíče a přístup:
    - klíč spravuje DataOps / Governance;
    - analytici klíč nevidí a zpětnou identifikaci neprovádějí; data engineer klíč také nevidí, notebook běží pod identitou pipeline nebo workspace a klíč čte z Key Vault;
    - riziko jmen ve volném textu je akceptováno, kontrola `SUBMISSION_TEXT` je pravidlo `free_text_pii`.

Matice rolí:

| Role | Bronze | Silver | Karanténa | Klíč a mapování identit |
| --- | --- | --- | --- | --- |
| Data engineer | čtení | čtení a zápis | čtení a zápis | bez přístupu k hodnotě klíče |
| DataOps / Governance | čtení | čtení | čtení | správa klíče a mapování |
| Analytik | bez přístupu k osobním tabulkám | čtení (pseudonymizovaný) | bez přístupu | bez přístupu |

Klasifikace sloupců:

| Třída | Obsah | Příklady |
| --- | --- | --- |
| Osobní | umožňuje identifikaci osoby | jméno, příjmení, datum narození, adresa, `DOCUMENT_ID`, e-mail, telefon, `SUBMISSION_TEXT` |
| Interní | provozní data bez přímé identifikace | klíče `_sk`, `_id`, `person_sk`, `person_crm_id`, částky, stavy, `_loaded_at`, pseudonymizované klíče `_key` |
| Veřejná | veřejně dostupná data | GTFS, zastávky PID, linky, počasí |

## B8. Požadavky na Bronze

Viz [požadavky na Bronze](03-pozadavky-na-bronze.md).

## B9. Ověření po načtení Azure SQL

Dvě vlastnosti zdrojů nelze zatím ověřit, protože tabulky Azure SQL nejsou v Bronze. Pro obě platí pravidla v B3 a B7. Po prvním načtení se provádí následující kontrola.

| Vlastnost | Kontrola | Důsledek |
| --- | --- | --- |
| Časová zóna Azure SQL | Porovnat časy událostí a prodejů kolem přechodu na letní čas 29. 3. 2026 (data jsou od 1. 1. do 1. 8. 2026). Chybí-li hodina 02:xx, jde o místní čas Europe/Prague; jinak o UTC | Opravit `source_timezone` v `meta_source_config`, přepočítat Silver, nastavit `_tz_verified = true` |
| Sloupce `APP_USER` | Zjistit, zda tabulka obsahuje `person_crm_id`, jméno a datum narození | Zvolit metodu párování podle B7, pravidlo 4; doplnit sloupce do tabulky osobních sloupců |

Omezení: smazání řádků v Azure SQL se nezachycuje (B6).
