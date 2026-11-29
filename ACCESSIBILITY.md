# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 92 / 100 | 100 / 100 |
| WAVE (Errors a Contrast Errors) | 2 Errors, 0 Contrast Errors | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Funkční navigace, chyběl viditelný fokus a skip link | Celá stránka ovladatelná přes Tab/Shift+Tab, skip link i :focus-visible fungují |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Řádkové odkazy měly klikací plochu menší než 24 × 24 CSS pixelů | Ruční kontrola v DevTools | `67d539e` | 2.5.8 |
| Tabulka dovedností při zvětšení 400 % (šířka 320 px) způsobovala vodorovné posouvání | Ruční test přiblížení v prohlížeči | `c3a0909` | 1.4.10 |
| Anglický název projektu „Quiz“ neměl označený jazyk pro čtečku obrazovky | Ruční revize HTML kódu | `76575b3` | 3.1.2 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Stránka se přepnula do tmavého pozadí (#121417), text zesvětlal (#f0f2f5) a přizpůsobily se i posuvníky prohlížeče. | Ano |
| prefers-contrast: more | Pozadí i text přešly do čistě černobílého kontrastu AAA, zmizel barevný přechod, zesílily okraje a odkazy se podtrhly. | Ano |
| prefers-reduced-motion: reduce | Vypnula se úvodní animace karet, posun tlačítek při najetí myší i plynulé rolování stránky. | Ano |
| prefers-reduced-transparency: reduce | Poloprůhledné pozadí karet se nahradilo plnou neprůhlednou barvou a zrušil se efekt rozostření (backdrop-filter). | Ano |
| forced-colors: active | Aplikovaly se systémové barvy (Canvas, CanvasText, LinkText, Highlight) a všechny karty i tlačítka mají zřetelný okraj. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky na stránce (profilový obrázek i obrázky u všech tří projektů) mají výstižný atribut `alt`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce se nenachází žádný předtočený zvukový ani obrazový záznam. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce nejsou žádná videa se zvukovou stopou. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce nejsou žádná videa vyžadující audiokomentář nebo textovou alternativu. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje žádné živé audio ani video vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce nejsou žádné předtočené videozáznamy. |
| 1.3.1 | Info and Relationships | A | Splněno | Struktura je tvořena sémantickými prvky (`header`, `nav`, `main`, `section`, `article`, `footer`), nadpisy `h1`–`h3` jdou postupně bez vynechání a tabulka používá `caption` a `th` se `scope`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá vizuálnímu zobrazení a dává smysl i při čtení čtečkou obrazovky. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny a navigace se neodkazují výhradně na tvar, barvu ani polohu prvků na obrazovce. |
| 1.3.4 | Orientation | AA | Splněno | Rozvržení je responzivní a funguje správně na výšku i na šířku bez uzamčení orientace. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není žádný formulář pro zadávání osobních údajů uživatele. |
| 1.4.1 | Use of Color | A | Splněno | Barva není jediným nositelem informace; odkazy v textu jsou podtržené a rozlišené typograficky i ohraničením. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast běžného textu vůči pozadí přesahuje poměr 9 : 1 ve světlém i tmavém režimu (minimum AA je 4,5 : 1). |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti písma i okrajů jsou zadány v relativních jednotkách (`rem`, `em`, `%`) a stránka je plně čitelná při zvětšení textu na 200 %. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý obsahový text je zapsán přímo v HTML, nikoliv jako obrázek textu. |
| 1.4.10 | Reflow | AA | Splněno | Při přiblížení na 400 % (šířka 320 px) se obsah plynule zalomí do jednoho sloupce bez vodorovného posouvání. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení karet, tabulky, navigačních tlačítek a obrys fokusu mají kontrastní poměr vůči pozadí vyšší než 3 : 1. |
| 1.4.12 | Text Spacing | AA | Splněno | Při úpravě řádkování, mezer mezi písmeny a slovy v DevTools se žádný text neořezává ani nepřekrývá díky `line-height: 1.6` a flexibilním výškám. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce se při najetí myší ani při zaostření nezobrazuje žádný dodatečný plovoucí obsah (tooltipy ani vyskakovací nabídky). |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy v navigaci, odkaz na e-mail i skip link lze plně ovládat pouze pomocí klávesnice (`Tab`, `Shift+Tab`, `Enter`). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus klávesnice nikde neuvízne a lze projít celou stránkou tam i zpět. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá žádné jednopísmenné klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce není žádný časový limit pro čtení ani interakci. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Úvodní animace karet trvá pouze 0,4 s a neopakuje se; při nastavení `prefers-reduced-motion: reduce` se animace zcela vypne. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádné blikající ani rychle se měnící prvky. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na úplném začátku stránky je umístěn funkční odkaz `.skip-link` („Přejít na obsah“), který přeskočí hlavičku a navigaci přímo na `#obsah`. |
| 2.4.2 | Page Titled | A | Splněno | Dokument má výstižný prvek `<title>`: „Jakub Eliášek – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí procházení prvky pomocí klávesy `Tab` odpovídá logickému čtení stránky shora dolů. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy (položky navigace i e-mailová adresa) mají jasný a srozumitelný text i mimo kontext věty. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jedná se o jednostránkovou prezentaci (single-page), nikoliv o rozsáhlý web s více samostatnými stránkami. |
| 2.4.6 | Headings and Labels | AA | Splněno | Všechny nadpisy (`O mně`, `Projekty`, `Dovednosti`, `Kontakt`) i popisek tabulky přesně vystihují obsah příslušné sekce. |
| 2.4.7 | Focus Visible | AA | Splněno | Každý aktivní prvek má při ovládání klávesnicí výrazný obrys pomocí `:focus-visible` (`outline: 3px solid`). |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nepoužívá žádnou pevně ukotvenou (`sticky` ani `fixed`) hlavičku či lištu, takže zaostřený prvek není nikdy zakrytý. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje žádná vícedotyková gesta ani tažení po dráze. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují standardně až při uvolnění tlačítka myši nebo dotyku (událost `click`). |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text všech odkazů se plně shoduje s jejich přístupným názvem pro hlasové ovládání a čtečky. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nereaguje na naklánění ani pohyb zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce nejsou žádné prvky ovládané přetahováním (drag-and-drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Všechny odkazy v navigaci i v obsahu mají nastaveno `min-height: 24px`, `min-width: 24px` a vnitřní odsazení, takže splňují minimální velikost 24 × 24 CSS pixelů. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Hlavní jazyk dokumentu je správně určen atributem `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Splněno | Cizojazyčný anglický název projektu je označen atributem `lang="en"`. |
| 3.2.1 | On Focus | A | Splněno | Pouhé přesunutí fokusu na odkaz nevyvolá přesměrování ani žádnou neočekávanou změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné vstupní formulářové prvky. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Hlavní navigace je umístěna v hlavičce se stálým pořadím položek. |
| 3.2.4 | Consistent Identification | AA | Splněno | Všechny navigační odkazy i karty projektů mají jednotný vzhled a chování. |
| 3.2.6 | Consistent Help (nové) | A | Splněno | Kontaktní e-mail je uveden na stále stejném místě v sekci `Kontakt` v dolní části stránky. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje žádné formuláře ani automatické ověřování vstupů. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádná vstupní pole vyžadující popisky nebo instrukce. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formuláře, u kterých by bylo nutné navrhovat opravu chyb. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neumožňuje odesílání právně závazných, finančních ani uživatelských dat. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka nevyžaduje zadávání žádných údajů v rámci vícekrokového procesu. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nevyžaduje přihlašování uživatele ani ověřování identity. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Používáme výhradně nativní sémantické HTML prvky (`a`, `nav`, `table`, `th`), které mají správnou roli i název bez nutnosti přepisování pomocí ARIA. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se dynamicky nezobrazují žádné stavové zprávy ani oznámení bez přesunu fokusu. |