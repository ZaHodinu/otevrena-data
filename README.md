# Otevřená data ZaHodinu

Souhrny cen z veřejných ceníků webových služeb v Česku a na Slovensku, souhrny měření webů českých a slovenských firem
a výsledky zkoušek WordPressu z naší dílny. Všechno pod licencí **CC BY 4.0**: data smíte převzít, upravit i použít
komerčně, jen uveďte zdroj.

Data vydává ZaHodinu ([zahodinu.cz](https://zahodinu.cz/)), služby kolem webů, programů a AI na dálku pro Česko a Slovensko.
Verze 1.0.0 z 7. 12. 2026. DOI: 10.5281/zenodo.24934025. English summary is at the end.

## Jak citovat

> ZaHodinu (2026). Otevřená data ZaHodinu: ceny webových služeb, měření webů firem a zkoušky WordPressu (verze 1.0.0)
> [datová sada]. Zenodo. https://doi.org/10.5281/zenodo.24934025

U čísla nebo grafu v článku stačí „Zdroj: ZaHodinu, zahodinu.cz, licence CC BY 4.0“. U čísel z měření webů (soubory
`mereni-*.csv`) připište i „seznam webů © přispěvatelé OpenStreetMap, ODbL“. Strojově čitelná citace je v souboru
`CITATION.cff`.

## Co je v balíku

| Soubor | Co obsahuje | Řádků | Stav k |
|---|---|---|---|
| `ceny-z-ceniku.csv` | dolní čtvrtina, medián a horní čtvrtina cen 18 služeb v Česku a 7 na Slovensku | 25 | 30. 11. 2026 |
| `mereni-souhrny.csv` | rychlost, přístupnost, měření před souhlasem s cookies, pošta domén, weby z AI tvůrců a weby na Webnode | 15 | 5. a 6. 12. 2026 |
| `mereni-rozlozeni-skore.csv` | kolik webů mělo které skóre rychlosti a přístupnosti na telefonu | 101 | 6. 12. 2026 |
| `dilna-wordpress-doplnky-php.csv` | 20 nejrozšířenějších doplňků WordPressu, každý zvlášť na PHP 8.2 až 8.5 a na WordPressu 7.2 RC5 | 120 | 4. a 5. 12. 2026 |
| `dilna-tlacitko-odstoupit-woocommerce.csv` | vestavěná funkce WooCommerce a pět bezplatných doplňků pro tlačítko „Odstoupit od smlouvy“ | 6 | 4. 12. 2026 |
| `datapackage.json` | popis a typ všech sloupců ([Frictionless Data](https://frictionlessdata.io/)) | | |

Všechny tabulky jsou CSV v kódování UTF-8 bez BOM, oddělovač je čárka, desetinná místa za tečkou, datum ve tvaru RRRR-MM-DD.
Kódy služeb a názvy sloupců se mezi verzemi nemění; nová čtení přibývají jako nové řádky s novým datem.

## 1. Ceny z ceníků (`ceny-z-ceniku.csv`)

Ceny jsme 30. 11. 2026 přečetli přímo na veřejných cenících českých a slovenských firem, které dělají, opravují a spravují weby.

- Počítají se jen ceny přečtené přímo na ceníku firmy. Ceny převzaté z výtahů a srovnávačů vynecháváme.
- Bez akčních cen (ceník uváděl akci nebo Black Friday) a bez nabídek s jiným rozsahem, než popisuje služba.
- Jedna firma se u jedné služby počítá jednou, s nejmenší částkou, kterou uvádí.
- Souhrn je jen u služeb, kde máme aspoň pět ceníků. Ostatní služby v souboru nejsou.
- Čtvrtiny a medián počítáme lineárně, stejně jako tabulkové programy, a zaokrouhlujeme podle výše částky.
- Jména firem ani nejnižší a nejvyšší cenu neuvádíme: chceme ukázat, kolik služba obvykle stojí, ne srovnávat firmy.
- Částky jsou tak, jak je ceník uvádí. Většina ceníků neříká, zda je cena s DPH, nebo bez ní, proto daň nedopočítáváme.

Čtení z 30. 11. 2026 připadlo na týden slev Black Friday; v lednu 2027 ceníky přečteme znovu mimo dobu slev a potom každé
čtvrtletí. Starší čtení v souboru zůstávají, takže časem bude vidět, jak se ceny mění.

## 2. Měření webů firem (`mereni-souhrny.csv`, `mereni-rozlozeni-skore.csv`)

Panel indexu webů ZaHodinu tvoří provozovny z [OpenStreetMap](https://www.openstreetmap.org/) s vlastním webem: 1 500
českých a 500 slovenských, po 150 a 50 v každém z deseti oborů, vybrané náhodně. Panel nezastupuje všechny firmy, jen
provozovny zapsané v OpenStreetMap. Pošta domén je změřená na celém panelu 5. 12. 2026. Rychlost, přístupnost a cookies jsou
ze zkušebního měření 6. 12. 2026 na náhodném výběru 800 webů panelu (odpovědělo 661). Weby z AI tvůrců nejsou z panelu: jsou
to veřejné weby z Common Crawl bez ohledu na zemi. Přesný vzorek každého čísla je ve sloupci `vzorek`. Pravidelný sběr indexu
začne 15. 1. 2027 (měsíčně, PageSpeed čtvrtletně); cookies v něm posuzujeme jen podle kódu stránky, ne v prohlížeči, takže
čísla o cookies z této verze s ním nebudou přímo srovnatelná.

| Téma | Jak jsme měřili |
|---|---|
| rychlost a přístupnost | Google PageSpeed Insights, úvodní stránka, telefon (Lighthouse 13.6, axe 4.14) |
| cookies | úvodní stránka v čistém prohlížeči Chrome bez kliknutí na liště souhlasu, šířka 390 px: osloví web měřicí nebo reklamní službu dřív, než návštěvník souhlasí? |
| pošta | veřejné záznamy DNS domén s poštou (MX, SPF, DMARC) |
| weby z AI tvůrců | veřejné weby na adresách platforem Lovable, Base44 a Replit podle Common Crawl (CC-MAIN-2026-47), úvodní stránka bez JavaScriptu |
| weby na Webnode | weby panelu na Webnode: úvodní stránka a mapa webu `sitemap.xml`; rychlost jen u 27 webů, tedy orientačně |

Jména webů ani výsledky jednotlivých firem nezveřejňujeme. Web vyřadíme z panelu na požádání (info@zahodinu.cz).
Seznam webů vychází z dat © přispěvatelé OpenStreetMap, dostupných pod licencí
[ODbL](https://www.openstreetmap.org/copyright).

## 3. Zkoušky z dílny (`dilna-*.csv`)

Zkoušky pouštíme v místním WordPress Playground (CLI 3.1.67) na čistém WordPressu bez obsahu se zapnutým záznamem chyb.
Každé kolo začíná kontrolním doplňkem, který schválně hlásí varování a zastaralý kód; kdyby ho zkouška nezachytila, výsledek
`v-poradku` by nic neznamenal.

**Doplňky a PHP** (`dilna-wordpress-doplnky-php.csv`): 20 nejrozšířenějších doplňků podle wordpress.org v den zkoušky.
Zkouška S06 (4. 12. 2026): WordPress 7.1.5 na PHP 8.2, 8.3, 8.4 a 8.5. Zkouška N13 (5. 12. 2026): WordPress 7.2 RC5 na PHP 8.3
a 8.4. Každý doplněk jsme zapnuli sám, načetli úvodní stránku, administraci, seznam doplňků a REST API (u N13 i editor nového
příspěvku) a přečetli záznam chyb PHP. Výsledek `v-poradku` znamená bez varování a zastaralého kódu, `hlasky` že se doplněk
zapnul, ale záznam obsahuje varování nebo zastaralý kód, `pad` kritickou chybu (i kód 500 nebo stránku, která neodpověděla)
a `nejde-zapnout` že ho WordPress odmítl zapnout (třeba kvůli verzi PHP). U zkoušky N13 rozhoduje o výsledku i hlášení
WordPressu, které vyvolal doplněk (bez doplňku nebylo), u S06 jen hlášení ze souborů doplňku. Sloupce `pady`, `varovani`,
`zastarale` a `poznamky` počítají v obou zkouškách jen hlášení ze souborů doplňku. Výklad zkoušky S06 s postupem přechodu
z PHP 8.2 je na stránce [Konec podpory PHP 8.2](https://zahodinu.cz/oprava-webu/konec-php-8-2/).

**Tlačítko pro odstoupení** (`dilna-tlacitko-odstoupit-woocommerce.csv`): WordPress 7.1.5 a WooCommerce 11.3.1 s českou
lokalizací, 4. 12. 2026. Každé vyzkoušené řešení jsme posoudili proti požadavkům § 1830a občanského zákoníku ve znění zákona
č. 159/2026 Sb., který platí od 1. 1. 2027: tlačítko na webu, prohlášení s druhým potvrzovacím tlačítkem a potvrzení e-mailem,
k tomu kvalita češtiny. Hodnocení `ano`, `vyhrada`, `ne`, nebo `nezjisteno`, když řešení nešlo vyzkoušet (pátý doplněk chce
registraci u cizí služby). Jde o technický popis, ne o právní radu. Snímky a tlačítko k vyzkoušení v prohlížeči jsou na stránce
[Tlačítko Odstoupit od smlouvy ve WooCommerce](https://zahodinu.cz/dilna/tlacitko-odstoupit-woocommerce/).

## Co data neříkají

- Ceny popisují veřejné ceníky. Firmy, které cenu uvádějí jen na dotaz, v souhrnu chybí, a pod stejným názvem služby se
  u různých firem skrývá různě velká práce.
- Měření se týká úvodní stránky v jeden den. Na podstránkách nebo v jiný den může být výsledek jiný.
- Zkouška doplňku na čistém WordPressu neříká, jak se doplněk chová na skutečném webu s další šablonou a dalšími doplňky.

## Verze

- 1.0.0 (7. 12. 2026): první vydání.

## Kontakt a opravy

Chybu v datech nebo žádost o vyřazení webu z panelu pište na info@zahodinu.cz. Opravy vyjdou v další verzi s novým DOI;
všechny verze zůstávají dostupné. Kdo chce odkazovat vždy na nejnovější verzi, použije DOI všech verzí ze stránky záznamu
na Zenodu.

## English summary

Open data by ZaHodinu (zahodinu.cz), a small Czech web services company, licensed under CC BY 4.0. Column names and
values are in Czech; `datapackage.json` describes every column.

- `ceny-z-ceniku.csv`: lower quartile, median and upper quartile of prices for web services (website builds, repairs,
  maintenance plans, hourly rates) read directly from public price lists of Czech (CZK) and Slovak (EUR) companies on
  30 November 2026. At least five price lists per service, no company names. Amounts as listed; most price lists do not say
  whether VAT is included. The first reading fell in the Black Friday week (sale prices excluded); each company counts once,
  with its lowest listed price.
- `mereni-*.csv`: summary indicators for a panel of business websites from OpenStreetMap (1,500 Czech and 500 Slovak; mail
  records for the whole panel, speed, accessibility and cookies for a random subsample of 800): mobile PageSpeed performance
  and accessibility scores, third-party tracking before cookie consent, SPF and DMARC records, plus public sites built with
  AI site builders (from Common Crawl, any country) and panel sites on Webnode. Measured 5 and 6 December 2026. Contains
  information from OpenStreetMap, available under the ODbL.
- `dilna-*.csv`: test results of the 20 most popular WordPress plugins activated one by one on a clean WordPress 7.1.5 with
  PHP 8.2 to 8.5 and on WordPress 7.2 RC5, and a comparison of six withdrawal button solutions for WooCommerce under the Czech
  Civil Code from 1 January 2027.

Please cite as: ZaHodinu (2026). Otevřená data ZaHodinu: ceny webových služeb, měření webů firem a zkoušky WordPressu
(version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24934025
