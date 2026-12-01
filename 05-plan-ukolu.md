# Plán úkolů – Silver guilda (dopoledne)

Aktualizováno: 1. 12. 2026 · pracovní návrh k odsouhlasení

Tento soubor je organizační přehled, nikoli nový standard. Platná pravidla a jejich změny patří do [standardu Silver](standards/Silver.md). Guilda připravuje společná pravidla; každý squad je ověřuje a implementuje ve svém projektu.

**Stav:** ⬜ neověřeno / otevřeno · 🟡 rozpracováno · ✅ hotovo · ⛔ blokováno. Stav ⬜ neznamená, že tým nic neudělal. **Termíny:** O = uvedený v podkladech (u čt/ne/út převedený na datum aktuálního týdne); I = navržený interní termín, nikoli požadavek vyučujících.

## Nejbližší termíny

| Datum | Odpovědnost | Výstup |
| --- | --- | --- |
| 3. 12. (O) | Guilda | Zveřejněný standard Silver V2 včetně katalogu a business definic |
| 6. 12. (O) | Každý squad | Připomínky ke standardům a issues o nedostatcích dat |
| 7. 12. (O) | Každý squad | První stažení GTFS (milník 4) |
| 8. 12. (O) | Guilda | Prezentace na lekci (10–15 minut) |
| 14.–20. 12. (O) | Každý squad | Druhé stažení GTFS |
| 2. polovina prosince (O) | Každý squad | Druhé načtení Azure SQL v přiděleném termínu |
| 11. 1. 2027, 23:59 (O) | Každý squad | Finální odevzdání |
| 12. 1. 2027 (O) | Každý squad | Obhajoba |

## 1. Úkoly guildy Silver

| ID | Do | Úkol | Hotovo, když… | Stav |
| --- | --- | --- | --- | --- |
| G01 | 3. 12. (O) | Aktualizovat standard na V2 | 3NF; deterministický hash business klíčů; UTC; SCD2; karanténa po tabulkách; SQL views místo MLV; konvence dopolední skupiny (schémata) a odkazy na společné konvence Git/Governance; odstraněny rozpory v ingestu a rozsahu GTFS/Golemio. | ⬜ |
| G02 | 3. 12. (O) | Silver Table Catalog | Katalog ve standardu V2 obsahuje všechny Silver tabulky: table name, grain, business key, source, SCD2, core/optional. | ⬜ |
| G03 | 3. 12. (O) | Business definice DPP | Vzorce, zdrojové sloupce a stavy pro čistý výnos, výtěžnost, nevymahatelnou pohledávku, recidivistu i další pojmy ze slovníku DPP; neověřené hodnoty označeny jako otevřené. | ⬜ |
| G04 | 3. 12. (I) | Historie a integrace | Popsána rekonstrukce stavů pohledávek, reklamací a vymáhání z událostí; GTFS SCD2 mezi dvěma staženími; Golemio snímky; pouze relevantní inkrementální zpracování. | ⬜ |
| G05 | 3. 12. (I) | Pseudonymizace a koordinace | S Governance dohodnuta normalizace, HMAC a správa tajného klíče, technické konvence a kostra notebooku; neověřené párování CESTUJICI–APP_USER není vydáváno za prokázanou vazbu. S Bronze sladěny požadavky na zdroje a metadata. | ⬜ |
| G06 | 3. 12. (O) | Publikovat V2 | Schválený aktuální standard zveřejněn; staré verze označeny NEPLATNÁ a odkazují na novou. | ⬜ |
| G07 | 7. 12. (I) | Zpracovat zpětnou vazbu squadů | Připomínky a issues sjednoceny; opravy nebo otevřené otázky evidovány, případně předány lektorům. | ⬜ |
| G08 | 8. 12. (O) | Prezentace guildy | Připraveno 10–15 minut: co navrhujeme a proč, neshody a nejasnosti, požadavky na ostatní guildy. | ⬜ |
| G09 | 8. 12. (I) | Vzor business transformace a další koordinace | S Governance sladěn vzor číselníků a příznaků v kostře notebooku; evidována doporučení k analytickým otázkám DPP a další potřebné ověření. | ⬜ |

### Co už máme k dispozici

- [Standard Silver](standards/Silver.md) – verze 0.1, označená jako návrh ke schválení; nepovažovat za hotovou V2.
- [Definice standardu](01-definice-standardu.md), [srovnání modelů](02-srovnani-modelu.md), [požadavky na Bronze](03-pozadavky-na-bronze.md).
- [Zjištění z dat](04-zjisteni-z-dat.md) – profilace Bronze týmu 09 včetně klíčů, sazeb a rizika kolizí identity. Jde o podklad, nikoli náhradu ověření každého squadu.
- Rozhodnutí lektorů: 3NF je schválena. Srovnání 3NF/Kimball/Data Vault není nutné opakovat.

## 2. Úkoly každého squadu

| ID | Do | Úkol | Hotovo, když… | Stav* |
| --- | --- | --- | --- | --- |
| S01 | 6. 12. (I) | Ověřit vazby interních tabulek | README obsahuje klíče mezi kontrolou, pohledávkou, platbou, vymáháním, reklamací a vratkou, ověřené nad Bronze. | ⬜ |
| S02 | 6. 12. (I) | Profilovat hodnoty a mapovat definice DPP | Zjištěny částky, stavy a kroky vymáhání, stavy reklamací a vratek (DISTINCT, počty); ke každé definici uvedeny sloupce/stavy, omezení a předpoklady. | ⬜ |
| S03 | 6. 12. (O) | Nahlásit nedostatky dat | Nejasnosti a chybějící údaje mají issue v repozitáři Silver guildy. | ⬜ |
| S04 | 6. 12. (O) | Připomínkovat standardy guild | Připomínky k Bronze, Silver a Git/Governance odevzdány příslušným guildám. | ⬜ |
| S05 | 7. 12. (O) | První GTFS (milník 4) | V přiděleném čase jednorázově stažen ZIP do Files s datem; tabulky pouze agency, routes, stops. | ⬜ |
| S06 | Po přepnutí (O) | Centrální Golemio | Vlastní sběr vypnut, dosavadní tabulky ponechány, připojen shortcut na centrální data a log; Silver zpracovává přírůstky. | ⬜ |
| S07 | Průběžně (O) | Počasí a ostatní zdroje | Historické počasí jednou a aktuální 1× denně v UTC; svátky 2026 a 2027 jednou; ostatní otevřená data dle zadání a platného standardu. | ⬜ |
| S08 | Po prvním načtení Azure SQL (I) | Ověřit Azure SQL | Nad Bronze ověřeny časová zóna, dostupné identifikátory APP_USER a vazby na prodeje/události; výsledek sdělen guildě. | ⬜ |
| S09 | 14.–20. 12. (O) | Druhé GTFS | Druhé jednorázové stažení po změně jízdních řádů; Silver zachytí změny dopravců, linek a zastávek pomocí SCD2. | ⬜ |
| S10 | 2. polovina prosince (O) | Druhé Azure SQL | Načteno v přiděleném termínu, nikoli denně; velké tabulky pouze v povoleném čase. | ⬜ |
| S11 | 4. 1. 2027 (I) | Implementovat Silver a ověřit kvalitu | Povinné tabulky a potřebné volitelné tabulky podle katalogu; business příznaky/číselníky, DQ, karanténa, historie, pseudonymizace, opakovatelnost. | ⬜ |
| S12 | 8. 1. 2027 (I) | Integrační kontrola a dokumentace | Čitelné analytické dotazy, SLO, logy běhů, DQ report, lineage, matice rolí, datový slovník, datové kontrakty, README a evidence kapacity dle V4. | ⬜ |
| S13 | 11. 1. 2027, 23:59 (O) | Odevzdání | Odevzdány požadované artefakty a důkazy dle zadání a platných standardů. | ⬜ |
| S14 | 12. 1. 2027 (O) | Obhajoba | Tým umí vysvětlit vlastní řešení a prokázat použitelnost Silver na otázkách DPP. | ⬜ |

\* Každý squad si své skutečné stavy eviduje ve vlastním repozitáři; tato tabulka je společný přehled povinností.

## 3. Otevřené otázky a závislosti

| Téma | Kdo řeší | Další krok |
| --- | --- | --- |
| CESTUJICI ↔ APP_USER | Squady ověřují, guilda sjednocuje | CESTUJICI nemá e-mail ani telefon; ověřit společný identifikátor či jiné bezpečné párování nad Bronze, evidovat nejednoznačné shody. |
| Časová zóna Azure SQL | Squady + guilda | Ověřit po načtení, neoznačovat odhad za potvrzenou zónu. |
| Konečné kroky vymáhání, dokončené vratky a stavy úhrad/reklamací | Squady + guilda | Zjistit skutečné hodnoty, vytvořit číselník a odsouhlasit business význam. |
| ADDITIONAL_COST | Guilda / lektoři | Zdrojové schéma obsahuje sloupec, zatímco prezentace DPP náklady z výnosu vylučuje. Ověřit význam a neměnit definici čistého výnosu bez rozhodnutí. |
| Dvě načtení Azure SQL | Bronze / lektoři | Review 4, snímky 13–14 výslovně stanovují dvě načtení, snímek 23 říká jednou; plán vychází ze snímků 13–14, rozpor ověřit. |
| Konvence a šablony | Git/Governance + Silver | Dohodnout odkazy na platné společné konvence; nepřebírat staré prefixy pro dopolední skupinu. |

## 4. Jak plán udržovat

- Ke každému úkolu lze doplnit odpovědného člena nebo squad a odkaz na issue/PR. Konkrétní rozdělení mezi T10–T13 zatím není určeno.
- Stav aktualizovat po dokončení výstupu, ne pouze po zahájení práce.
- Na příští lekci aktualizovat termíny podle rozhodnutí lektorů; nové požadavky nevydávat za staré.
- Platí hierarchie: šetření kapacity → zadání a rozhodnutí lektorů → standardy guild → README squadu. Fabric SQL již znovu nedotazovat.

## Podklady

- Guildy_a_squady_review4.pptx, snímky 3–7 (odpovědnosti, termíny), 9–16 a 20–21 (konvence a ingest), 26–31 (Silver).
- Co_data_znamenaji_pro_DPP_Silver.pptx, snímky 9–12 (definice), 14–16 (odpovědnosti a akční kroky).
- Zadani_projektu_v4.docx (finální výstupy a termíny; kde je změněn Review 4, platí novější rozhodnutí).
- Aktuální dokumenty repozitáře uvedené výše.

Termíny označené I jsou návrhem plánování, nikoli oficiálními milníky. Samostatné úplné zadání milníku 4 a aktuální individuální harmonogramy Azure SQL nejsou v použitých podkladech k dispozici; je nutné je doplnit, až budou ověřeny.
