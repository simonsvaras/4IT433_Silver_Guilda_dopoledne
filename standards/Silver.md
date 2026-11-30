# Standard vrstvy Silver
Verze 0.1 · Stav návrh ke schválení guildou Silver · Projekt Pražská doprava v MS Fabric

Tento dokument popisuje standart vrstva Silver projektu Pražská doprava v předmětu 4IT433. Vrstva Silver založená na čištěných entitách ve třetí normální formě (3NF). Tento standard popisuje pravidla pro pojmenování, typy a časy, deduplikaci, kvalitu dat, historizaci, pseudonymizaci a vstupy z Bronze. 

## Část B. Pravidla

### B1. Rozsah a model

1. Silver je čištěná, typově správná, deduplikovaná a propojená vrstva. Analytik z ní odpoví na otázku DPP jedním čitelným dotazem.
2. Silver **musí** obsahovat čištěné entity ve 3NF. Zdroje Fabric SQL jsou již normalizované, proto vzniká jedna tabulka na zdrojovou tabulku. Nenormalizované zdroje (API, GTFS) se rozdělí do 3NF. Fakta a dimenze (dimenzionální model) jsou Gold a do Silver nepatří.
3. Každý řádek má povinné technické sloupce (B2), mimo jiné metadata původu `_source`, `_run_id`, `_ingested_at`. Identity z různých zdrojů se propojují mapovacími tabulkami `silver_map_*` s uvedením metody a stavu shody (`match_method`, `match_status`).
4. Číselníky `silver_ref_*` sjednocují hodnoty (druh dopravy, linka, stav, prodejní kanál). Příklad: kanál `app` a `mobile_app` je `APP`.
5. Append-only platí pro Bronze. Obsah řádků se nemění. Silver se plní podle B4 a **musí** být možné kdykoli celý přepočítat z Bronze.
6. Hashování probíhá výhradně v Silver. Bronze žádné hashe neobsahuje. Hashují se:
   - Pseudonymizované klíče `passenger_key`, `email_key`, `phone_key`, `document_key`. Používá se HMAC-SHA256 z hodnoty identity (`person_sk` pro osobu, e-mail, telefon, číslo dokladu), viz B7.
   - Obsah řádku. Používá se SHA-256 nad obchodními sloupci bez technických sloupců s prefixem `_`, počítaný po pseudonymizaci. Slouží k rozhodnutí při shodě klíče (B4) a k detekci změny u SCD2 (B6).

   Zdrojové klíče `_sk` a `_id` se nehashují a zachovávají se beze změny (B4). `person_sk` a `person_crm_id` jsou interní identifikátory (B7).
7. Transformace běží v Python notebooku bez Sparku (`polars` nebo `duckdb`, `deltalake`). Denní spotřeba týmu nesmí překročit 5 % kapacity.

### B2. Pojmenování

Názvy **musí** být psány malými písmeny, ve `snake_case`, bez diakritiky, s prefixem vrstvy. Tabulka odvozená ze zdrojové tabulky zachová název zdroje.

| Objekt | Pravidlo | Příklad |
|---|---|---|
| Tabulka ze zdrojové entity | `silver_<název zdrojové tabulky>` | `silver_prepravni_kontrola` |
| Historizovaná tabulka (SCD2) | Sufix `_hist` | `silver_gtfs_route_hist` |
| Denní snímek | Sufix `_snap` | `silver_rt_vehicle_position_snap` |
| Číselník | `silver_ref_<název>` | `silver_ref_sales_channel` |
| Mapování mezi zdroji | `silver_map_<zdroj>_to_<cíl>` | `silver_map_internal_stop_to_gtfs_stop` |
| Metadatová tabulka | `meta_<název>` | `meta_dq_rule` |
| Sloupec převzatý ze zdroje | Název zdroje malými písmeny, beze změny | `inspection_case_sk`, `payment_amount` |
| Technický identifikátor ze zdroje | Sufix `_sk` | `receivable_sk` |
| Byznys identifikátor ze zdroje | Sufix `_id`. `_sk` i `_id` se zachovají oba | `receivable_id` |
| Pseudonymizovaný klíč | Sufix `_key` | `passenger_key`, `email_key` |
| Okamžik v UTC | Sufix `_at` u sloupce převedeného do UTC | `inspected_at`, `payment_at` |
| Místní (pražské) datum a hodina odvozené z okamžiku | Sufix `_local_date`, `_local_hour` | `inspected_local_date` |
| Kalendářní datum bez času | Sufix `_date` | `due_date` |
| Čas jako počet sekund od začátku provozního dne | Sufix `_sec` | `departure_time_sec` |
| Odvozená částka | Sufix `_amount` | `surcharge_paid_amount` |
| Příznak (boolean) | Prefix `is_` | `is_outside_validity` |
| Původní hodnota před mapováním | Sufix `_raw` | `channel_raw` |
| Technický sloupec | Prefix `_` | `_source`, `_run_id`, `_ingested_at` |

Sufixy `_at`, `_date`, `_amount` a prefix `is_` se používají pro nové a odvozené sloupce. Sloupce převzaté ze zdroje se nepřejmenovávají. Výjimkou jsou okamžiky převedené do UTC (B3), které dostanou sufix `_at`. Původní hodnota okamžiku zůstává v Bronze. Do Silver se ukládá jen u zdrojů s neověřenou zónou (B3).

Povinné technické sloupce každé Silver tabulky:

| Sloupec | Obsah |
|---|---|
| `_source` | Název zdroje |
| `_run_id` | Běh, který řádek načetl do Bronze. V tabulkách `meta_dq_*` je `_silver_run_id` běh transformace Silver. |
| `_ingested_at` | Čas načtení do Bronze v UTC |
| `_dq_issues` | Kódy porušených DQ pravidel oddělené středníkem. Prázdná hodnota znamená bez nálezu. |

Historizované tabulky mají navíc `_valid_from`, `_valid_to`, `_is_current`.

### B3. Datové typy, časy a formáty

Okamžiky se ukládají v UTC, kalendářní data v místním pražském kalendáři. Srovnání s kalendářním dnem (svátky, víkendy, lhůty splatnosti, platnost revizora) se dělá nad místním datem.

1. Okamžik **musí** být `datetime2` v UTC. Zdroj bez časové zóny se před uložením převede podle zóny zdroje (tabulka níže).
2. U okamžiku, který se seskupuje podle dne nebo hodiny (kontrola, platba, prodej, událost), se vedle sloupce `_at` ukládá `_local_date` a `_local_hour` (např. `payment_at`, `payment_local_date`, `payment_local_hour`).
3. Sloupce typu `date` (`issue_date`, `due_date`, `action_date`) se nepřevádějí. Zůstávají místním datem.
4. Okamžik rozdělený ve zdroji na datum a čas (`inspection_date` typu `date` a `inspection_time` jako text `HH:MM:SS`) se složí do jednoho místního času a převede do UTC. Čas bez data (např. `1970-01-01 07:12:00`) je chyba.
5. Částky mají typ `decimal(18,2)` a uvádí se měna. Pokud zdroj měnu neuvádí, platí CZK a zapíše se do datového slovníku.
6. Texty se oříznou (trim). Prázdný řetězec je `NULL`. Kódy (stav, kanál, druh dopravy) se sjednocují přes `silver_ref_*`. Výjimkou je `NULL` ve sloupci `document_type`, který se mapuje na `NONE` (B4). U ostatních sloupců se `NULL` do číselníku nemapuje.
7. Boolean. `A`, `Y`, `1`, `true` se převedou na `true`. `N`, `0`, `false` se převedou na `false`. Jiná hodnota se převede na `NULL` s DQ varováním.
8. Data mimo rozsah.
   - Datum narození v budoucnosti nebo před `1900-01-01` se nahradí `NULL` (v Silver `birth_year = NULL`) a vznikne varování `birthdate_out_of_range`. Okamžik události (kontrola, platba, prodej) v budoucnosti se u nepovinného sloupce nahradí `NULL` a vznikne DQ varování. Budoucí data, která budoucí být mohou (konec platnosti, `due_date`, `valid_to`), se neomezují.
   - Datum narození, ze kterého k datu běhu plyne věk nad 110 let, zůstává beze změny a vznikne varování `birthdate_implausible`. Kontrola běží nad hodnotou z Bronze, protože Silver ukládá jen `birth_year`.
9. GTFS čas přes 24:00 (např. `25:10:00`) se ukládá jako provozní datum a počet sekund (`_sec`). Převod na okamžik se počítá od poledne provozního dne v místním čase minus 12 hodin.
10. Sloupec `_loaded_at` z Bronze (text ISO 8601 v UTC) se převádí na `datetime2`.

| Zdroj | Zóna | Pravidlo |
|---|---|---|
| Fabric SQL (přepravní kontrola, péče o cestující) | `Europe/Prague` včetně letního času, bez označení zóny | Převést z `Europe/Prague` do UTC u všech sloupců `datetime2` (např. `CREATED_AT`, `PAYMENT_TIMESTAMP`, `SUBMITTED_AT`). |
| Azure SQL (prodej, aplikace) | Parametr `source_timezone` v `meta_source_config` | Do ověření se čas ukládá i v původní podobě (`_raw`) a UTC sloupec nese příznak `_tz_verified = false`. Ověření viz B9. |
| API se známým posunem | Podle odpovědi | Převést na UTC. |
| API, kde zónu určuje požadavek (Open-Meteo) | Podle parametru požadavku | Převést na UTC a evidovat použitou zónu. |
| GTFS | Místní pražský provozní den | Pravidlo 9 v B3. |

Metadatová tabulka `meta_source_config` obsahuje pro každý zdroj sloupce `source`, `source_timezone` a `tz_verified`.

**Přechod letního a zimního času**

- **Letní čas.** Hodina, která neexistuje (02:00 až 02:59 v poslední neděli v březnu), je vada dat. Vznikne DQ varování a hodnota se převede knihovním posunem o hodinu vpřed.
- **Zimní čas.** U opakované hodiny se použije první výskyt (UTC+2) a vznikne DQ varování.

### B4. Čištění, deduplikace a číselníky

Chybějící hodnoty se nedoplňují odhadem. Každá oprava **musí** být pojmenovaným DQ pravidlem s kódem v `meta_dq_rule`.

1. **Zrnitost.** Klíč Silver tabulky odpovídá její zrnitosti. U historizovaných entit je to entita a období platnosti, u snímků entita a datum snímku. Řádky lišící se v klíči nejsou duplicity.
2. **Zápis.** Silver se plní `MERGE` podle klíče. Pokud prodej 4711 přijde nejdřív jako `PAID` a později s novějším `UPDATED_AT` jako `CANCELLED`, platí `CANCELLED`. Tabulky bez `MERGE` (jednorázové načtení Fabric SQL) se sestaví jednou z Bronze.
3. **Shoda klíče a času verze.** Mají-li dva řádky stejný klíč a stejný `UPDATED_AT`, nebo tabulka sloupec verze nemá (celá sada Fabric SQL má jen `CREATED_AT`), rozhoduje v tomto pořadí:
   1. Pozdější `_ingested_at`. U Fabric SQL se tento krok přeskakuje, protože všechny řádky mají stejný `_ingested_at`.
   2. Pokročilejší stav podle `sort_order` v `silver_ref_*` (např. `CANCELLED` před `PAID`).
   3. Nejmenší hash obsahu řádku.

   Plně shodné řádky se sloučí. K ostatním vznikne DQ varování k ruční revizi.
4. Zdrojové klíče se nepřepisují. `_sk` i `_id` se uloží oba beze změny. Identifikátory napříč zdroji (včetně GTFS ID) se ukládají jako text, s trim a beze změny velikosti písmen.
5. **Číselníky.** Sjednocují se druh dopravy, linky, stavy, kanály a typy dokladu. Číselník `silver_ref_*` má sloupce `code`, `name`, `sort_order`. Původní hodnota zůstává v `_raw`. Kanál `mobile_app` i `App` je `APP`, původní hodnota je v `channel_raw`. Typ dokladu `NONE` a prázdná hodnota (`NULL`) znamenají „bez dokladu“ a mapují se na `NONE`. Svátky jsou v číselníku `silver_ref_holiday`.
6. **Mapování mezi zdroji** (zastávky na GTFS, cestující na uživatele aplikace). `silver_map_*` má `match_status` (`matched`, `ambiguous`, `unmatched`), `match_method` a zdrojový i cílový klíč. Při dvou a více kandidátech je stav `ambiguous`. Zastávky se na GTFS mapují podle společného ID. Pokud chybí, mapují se podle normalizovaného názvu a vzdálenosti souřadnic do prahu uloženého v `meta_dq_rule`. Ostatní zůstávají `unmatched`.
7. Chybí-li nadřazený záznam (pohledávka ke kontrole, která v Silver není), řádek zůstává a vznikne DQ varování `orphan_fk`.

### B5. Kvalita dat a karanténa

DQ pravidla jsou řádky v tabulce. Notebook je při každém běhu vyhodnotí a výsledek zapíše. Z něj vzniká DQ report.

| Tabulka | Obsah |
|---|---|
| `meta_dq_rule` | `rule_id`, tabulka, sloupec, popis, závažnost (varování nebo karanténa), výraz nebo práh, akce, aktivní |
| `meta_dq_result` | `_silver_run_id`, `rule_id`, počet zkontrolovaných řádků, počet selhání, čas vyhodnocení |
| `meta_dq_quarantine` | Zdrojová tabulka, klíč řádku, `rule_id`, `_silver_run_id`, důvod, obsah řádku |

`meta_dq_quarantine` může obsahovat osobní údaje. Přístup je omezen stejně jako k Bronze (B7).

| Situace | Reakce |
|---|---|
| Zcela nepoužitelný záznam (kontrola bez ID) | Do Silver nejde, přesouvá se do karantény. |
| Nepřevoditelná povinná hodnota (platba s textem „abc“ místo částky) | Do Silver nejde, přesouvá se do karantény. |
| Vadná nebo nereálná nepovinná hodnota | Řádek je v Silver, hodnota je `NULL`, DQ varování. |
| Záznam v rozporu s platností (kontrola od revizora mimo jeho období platnosti) | Řádek zůstává s `is_outside_validity = true` (otázka 7). |
| Odkaz na neexistující nadřazený záznam | Řádek zůstává, `orphan_fk`. |
| Neznámá hodnota číselníku | Řádek zůstává, kód je `NULL`, původní hodnota v `_raw`, DQ varování. |
| Nejednoznačný nebo neexistující místní čas při přechodu času | Řádek zůstává, převod podle B3, DQ varování. |
| Anomálie objemu (např. 300 prodejů za den místo obvyklých 30 000, práh v `meta_dq_rule`) | Zápis do Silver se neprovede. DataOps / Governance dostane upozornění z pipeline (Teams nebo Outlook). Načítání do Bronze pokračuje. |

Minimální sada pravidel pro každou Silver tabulku zahrnuje unikátnost klíče, povinné sloupce bez `NULL`, známé hodnoty číselníků, data v rozumném rozsahu, existující odkazy na nadřazené záznamy a počet řádků odpovídající očekávání.

Úplné denní sběry z API se vykazují jako podíl úspěšných stažení za den z logu stažení. Log obsahuje i neúspěšné pokusy.

| Kód DQ pravidla | Podmínka | Reakce |
|---|---|---|
| `orphan_fk` | Odkaz na neexistující nadřazený záznam | Varování |
| `surcharge_due_zero` | `SURCHARGE_DUE = 0` | Varování |
| `birthdate_implausible` | Věk nad 110 let | Varování, hodnota se nemění |
| `birthdate_out_of_range` | Datum narození v budoucnosti nebo před `1900-01-01` | Varování, `birth_year = NULL` |
| `dup_tiebreak` | Shoda klíče a času verze, rozhodnuto pravidlem B4, bod 3 | Varování k revizi |
| `dst_nonexistent_hour` | Neexistující místní čas při přechodu na letní čas | Varování |
| `dst_repeated_hour` | Opakovaná hodina při přechodu na zimní čas | Varování |
| `free_text_pii` | E-mail, telefon nebo příjmení ve volném textu | Maskování, nález v karanténě |
| `ref_unknown` | Neznámá hodnota číselníku | Varování |
| `volume_anomaly` | Objem pod prahem | Zápis do Silver se neprovede |
| `bool_unknown` | Boolean hodnota mimo `A`, `Y`, `1`, `true`, `N`, `0`, `false` | Varování, hodnota `NULL` |
| `hist_overlap` | Překrývající se období nebo konec platnosti před začátkem v `_hist` | Varování |
| `key_incomplete` | Chybí vstup pro pseudonymizovaný klíč | Varování, klíč `NULL` |
| `time_no_date` | Čas bez data (např. `1970-01-01 07:12:00`) | Řádek se opraví složením data a času podle B3, jinak varování |

### B6. Historizace

Historie se uchovává jen u dat, která se mění a jejichž historii potřebuje některá otázka DPP. Jinak se ukládá aktuální stav.

| Data | Způsob | Poznámka |
|---|---|---|
| Linky, dopravci, zastávky (GTFS, seznam zastávek PID) | SCD2 s `_valid_from`, `_valid_to`, `_is_current`, tabulka `_hist` | Platnost verze se odvozuje z data snímku, které Bronze ukládá. |
| Uživatelé aplikace, texty mimořádností | SCD2 | Změna se pozná porovnáním hashe obsahu řádku. |
| Polohy vozidel, odjezdy | Denní snímek `_snap`, jeden řádek na vozidlo a snímek | Bez duplicit při opakovaném zpracování. |
| Tabulky z Fabric SQL (načítá se jednou) | Jednorázově z Bronze, bez `MERGE` a SCD2 | Průběh pohledávky se skládá z datovaných událostí (vznik, platba, kroky vymáhání). |
| Revizoři | Období platnosti `valid_from`, `valid_to` převzaté ze zdroje | Prázdné `valid_to` znamená „platí dosud“. Kontrola je mimo platnost, pokud k jejímu místnímu datu neexistuje platné období. |
| Cestující | Jen aktuální stav | Zdroj má jednu verzi. |
| Azure SQL (prodeje, aplikace) | Bronze ukládá všechny verze řádků. Silver bere poslední verzi podle `UPDATED_AT` (předpokládaný sloupec, ověří se po načtení, B9). | SCD2 jen tam, kde ho otázka potřebuje. Velké tabulky (`APP_EVENT`, `TICKET_SALE`) se nehistorizují. |

Klíč `silver_*_hist` je entita a začátek platnosti. Překrývající se období a konec platnosti před začátkem jsou DQ varování. Když linku 170 od 1. 12. převezme jiný dopravce, vznikne nová verze a kontrola z listopadu zůstane spojená s původním dopravcem.

Smazání řádků v Azure SQL se nezachycuje. Storna jsou změna přes `UPDATED_AT`. Snímek klíčů nebo CDC je vzhledem k limitu kapacity drahý.

### B7. Pseudonymizace a ochrana osobních údajů

Silver **nesmí** obsahovat nepseudonymizované osobní údaje. Výjimkou je `meta_dq_quarantine` (B5), k níž platí stejný omezený přístup jako k Bronze. Původní hodnoty zůstávají jen v Bronze. Role analytika k jeho tabulkám s osobními údaji nemá přístup (OneLake security). S osobními údaji se nakládá jako se skutečnými, i když jsou data syntetická.

| Tabulka | Osobní sloupce | Náhrada v Silver |
|---|---|---|
| `CESTUJICI` | Jméno, příjmení, celé jméno, datum narození, adresa, `DOCUMENT_ID` | `passenger_key`, `birth_year`, `city_district`, `document_key` |
| `PODNET_CESTUJICIHO` | `FIRST_NAME`, `LAST_NAME`, `CONTACT_EMAIL`, `SUBMISSION_TEXT` (volný text) | `email_key`. V textu se e-maily, telefony a jména nahradí `[skryto]`. |
| `APP_USER` | E-mail, telefon, jméno. Do ověření sloupců po načtení do Bronze platí všechny jako osobní. | `email_key`, `phone_key` |

1. Pseudonym je klíčovaný hash (HMAC-SHA256). Tajný klíč leží v Azure Key Vault nebo ve Fabric connections, nikdy v kódu ani v Gitu, a nemění se. Stejný vstup dává vždy stejný výstup.
2. Každý typ identity má vlastní klíč (`email_key`, `phone_key`, `document_key`, `passenger_key`). Klíč se nepočítá z neúplných vstupů. Chybí-li některý, je `NULL` a vznikne DQ varování.
3. `passenger_key` v `CESTUJICI` se odvozuje z `person_sk` (HMAC). `person_sk` a `person_crm_id` jsou interní identifikátory, zůstávají v Silver a nejsou osobním údajem. `passenger_key` slouží jako pseudonymní klíč osoby pro propojení napříč zdroji. Jméno a datum narození se nepoužívají jako klíč osoby uvnitř Fabric SQL.
4. **Propojení `CESTUJICI` a `APP_USER`.**
   - `CESTUJICI` nemá e-mail ani telefon.
   - Párování probíhá v transformaci nad hodnotami z Bronze před pseudonymizací. Do `silver_map_passenger_to_app_user` se ukládají jen klíče, `match_method` a `match_status`.
   - Pořadí metod:
     1. Společné ID (`person_crm_id`, pokud ho `APP_USER` obsahuje).
     2. Normalizované jméno, příjmení a celé datum narození.
   - Normalizace používá velká písmena, odstraňuje diakritiku a okrajové mezery a ponechává jednu mezeru mezi slovy.
   - Shoda s více kandidáty je `ambiguous`, žádná shoda je `unmatched`.
5. **Zobecnění.** Datum narození na rok (`birth_year`), adresa na městskou část (`city_district`). `PERSON_REGISTRATION` je země adresy osoby a zachovává se jako `registration_country`. Typ dokladu `document_type` zůstává.
6. **Správa klíče a přístup.**
   - Klíč spravuje DataOps / Governance.
   - Analytici klíč nevidí a zpětnou identifikaci neprovádějí. Data engineer klíč také nevidí. Notebook běží pod identitou pipeline nebo workspace a klíč čte z Key Vault.
   - Riziko jmen ve volném textu je akceptováno. Kontrola `SUBMISSION_TEXT` je pravidlo `free_text_pii`.

**Matice rolí**

| Role | Bronze | Silver | Karanténa | Klíč a mapování identit |
|---|---|---|---|---|
| Data engineer | Čtení | Čtení a zápis | Čtení a zápis | Bez přístupu k hodnotě klíče |
| DataOps / Governance | Čtení | Čtení | Čtení | Správa klíče a mapování |
| Analytik | Bez přístupu k osobním tabulkám | Čtení (pseudonymizovaný) | Bez přístupu | Bez přístupu |

**Klasifikace sloupců**

| Třída | Obsah | Příklady |
|---|---|---|
| Osobní | Umožňuje identifikaci osoby | Jméno, příjmení, datum narození, adresa, `DOCUMENT_ID`, e-mail, telefon, `SUBMISSION_TEXT` |
| Interní | Provozní data bez přímé identifikace | Klíče `_sk`, `_id`, `person_sk`, `person_crm_id`, částky, stavy, `_loaded_at`, pseudonymizované klíče `_key` |
| Veřejná | Veřejně dostupná data | GTFS, zastávky PID, linky, počasí |

### B8. Požadavky na Bronze

„Existující“ označuje požadavek uvedený v zadání. „Odvozený“ vychází z pravidel tohoto dokumentu.

| Požadavek | Zdroj dat | Zdůvodnění | Stav |
|---|---|---|---|
| Technické sloupce `_source`, `_ingested_at`, `_run_id` na každém řádku | Všechny | Lineage, deduplikace, vazba na log běhu | Existující. V Bronze týmu 09 je jen `_loaded_at`. Pro tabulky Fabric SQL se hodnoty v Silver odvodí z `_loaded_at`, nové zdroje je mají od začátku. |
| `_loaded_at` jako `datetime2` nebo text ISO 8601 v UTC | Všechny | Jednoznačný čas načtení | Odvozený (v Bronze týmu 09 je nyní text). |
| Append-only, obsah beze změny | Všechny | Silver lze kdykoli přepočítat. | Existující |
| Plné načtení všech tabulek Fabric SQL jedním během se stejným `_run_id`, bez dalšího přístupu ke zdroji | Fabric SQL | Konzistentní vazby. Zdroj se znovu dotazovat nesmí. | Existující. V Bronze týmu 09 nelze ověřit, protože `_run_id` chybí (jen `_loaded_at`). |
| První plné načtení, dál jen přírůstky podle `UPDATED_AT` nebo `CREATED_AT` (sloupce Azure SQL se ověří po načtení), nejvýše jednou denně. Překryv okna 2 až 3 dny. | Azure SQL | Pozdě dorážející záznamy. Duplicity z překryvu odstraní Silver. | Existující, překryv okna je odvozený. |
| Zachovat všechny verze změněných řádků | Azure SQL | Verze jsou podklad pro stav v čase a storna. | Odvozený |
| Zdrojová časová zóna v metadatech, časy beze změny | Fabric SQL, Azure SQL | Zóna je potřeba pro převod na UTC. | Odvozený |
| Typy a částky beze ztrátového převodu, ztráty zdokumentovat | Fabric SQL, Azure SQL | Fabric SQL nelze načíst znovu. | Odvozený |
| Technický `_sk` i byznys `_id` klíč beze změny | Fabric SQL | Vazby ve zdroji vedou přes `_sk`. | Odvozený |
| Surové odpovědi API jako soubory, stažení nejvýše jednou denně | API a otevřená data | Nelze volat API opakovaně kvůli stejným datům. | Existující |
| Datum snímku u denních souborů | GTFS, zastávky PID | Platnost verzí v SCD2. | Odvozený |
| Čas pozorování ze zdroje | Golemio | Deduplikace poloh a odjezdů. | Odvozený |
| Evidence časového pásma požadavku | Open-Meteo | Převod na UTC. | Odvozený |
| Log všech pokusů o stažení, i neúspěšných | API a denní sběr | Metrika úplnosti sběru. | Existující |
| Zachycení změny schématu (schema drift) | Azure SQL, API | Nový sloupec se neztratí. | Existující |
| Omezený přístup k tabulkám s osobními údaji | `CESTUJICI`, `PODNET_CESTUJICIHO`, `APP_USER` | Pseudonymizace probíhá až v Silver. | Odvozený |

### B9. Ověření po načtení Azure SQL

Dvě vlastnosti zdrojů nelze zatím ověřit, protože tabulky Azure SQL nejsou v Bronze. Pro obě platí pravidla v B3 a B7. Po prvním načtení se provádí následující kontrola.

| Vlastnost | Kontrola | Důsledek |
|---|---|---|
| Časová zóna Azure SQL | Porovnat časy událostí a prodejů kolem přechodu na letní čas 29. 3. 2026 (data jsou od 1. 1. do 1. 8. 2026). Chybí-li hodina 02:xx, jde o místní čas `Europe/Prague`, jinak o UTC. | Opravit `source_timezone` v `meta_source_config`, přepočítat Silver, nastavit `_tz_verified = true`. |
| Sloupce `APP_USER` | Zjistit, zda tabulka obsahuje `person_crm_id`, jméno a datum narození. | Zvolit metodu párování podle B7, pravidlo 4. Doplnit sloupce do tabulky osobních sloupců. |

Omezení. Smazání řádků v Azure SQL se nezachycuje (B6).
