# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 92 | 100 |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors, 3 Alerts | 0 Errors, 0 Contrast Errors, 0 Alerts |
| Test klávesnicí | malé odkazy v navigaci | Vše ovladatelné přes Tab |

## Nalezené problémy a jejich opravy
| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Znak `+` v tabulce, slovo „Screenshot“ v `alt` a přetékající obrázky při 400 % | W3C validátor, WAVE, zoom | `c102c59` | 1.1.1, 1.4.10 |
| Malé odkazy v navigaci a slabý fokus | Lighthouse, klávesnice | `ef4f2b7` | 2.4.7, 2.5.8 |
| Anglické názvy projektů bez atributu `lang="en"` | Kontrola HTML, VoiceOver | `cecd005` | 3.1.2 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmave pozadí, světlý text, tmavé posuvníky | Ano |
| prefers-contrast: more | Černobílý kontrast, silnější okraje, podtržené odkazy | Ano |
| prefers-reduced-motion: reduce | Bez animace karet a bez plynulého rolování | Ano |
| prefers-reduced-transparency: reduce | Plná barva karet bez rozostření | Ano |
| forced-colors: active | Systémové okraje karet a výrazný fokus | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky mají alt |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není audio ani video |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není video |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není video |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živé vysílání |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není video |
| 1.3.1 | Info and Relationships | A | Splněno | Sémanticke tagy, nadpisy h1–h3, tabulka s caption a scope |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v HTML odpovídá zobrazení |
| 1.3.3 | Sensory Characteristics | A | Splněno | Text nespoléhá jen na barvu nebo tvar |
| 1.3.4 | Orientation | AA | Splněno | Funguje na výšku i na šířku |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce nejsou formuláře |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou i podtržené |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce není zvuk |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu i odkazů nad 4,5:1 |
| 1.4.4 | Resize Text | AA | Splněno | Při 200 % se nic neztratí |
| 1.4.5 | Images of Text | AA | Splněno | Text je přímo v HTML |
| 1.4.10 | Reflow | AA | Splněno | Při 320 px a 400 % bez vodorovného posuvníku |
| 1.4.11 | Non-text Contrast | AA | Splněno | Fokus a okraje mají kontrast přes 3:1 |
| 1.4.12 | Text Spacing | AA | Splněno | Při zvetšení mezer v DevTools se nic nepřekrývá |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce nejsou vyskakovací okna při hoveru |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy jdou projít přes Tab a Enter |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus nikde neuvízne |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá klávesové zkratky |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou časové limity |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce není běžící ani automatický obsah |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Nic na stránce nebliká |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku je skip link na #obsah |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný title |
| 2.4.3 | Focus Order | A | Splněno | Tab prochází prvky logicky shora dolů |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Každý odkaz jasne říká, kam vede |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web má jen jednu stránku |
| 2.4.6 | Headings and Labels | AA | Splněno | Výstižné nadpisy, aria-label a caption tabulky |
| 2.4.7 | Focus Visible | AA | Splněno | Viditelný rámeček přes :focus-visible |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Žádná sticky lišta fokus nezakrývá |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nepoužívá gesta |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují až po uvolnění kliku |
| 2.5.3 | Label in Name | A | Splněno | Text odkazů odpovídá přístupnému názvu |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nepoužívá pohyb zařízení |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce není žádné přetahování |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají padding nad 24 × 24 px |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Na html je lang="cs" |
| 3.1.2 | Language of Parts | AA | Splněno | Anglické názvy projektů mají lang="en" |
| 3.2.1 | On Focus | A | Splněno | Zaostření prvku nic nečekaně nemění |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou formuláře |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web má jen jednu stránku |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejne prvky jsou značené stejně |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Web má jen jednu stránku |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce nejsou formuláře |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou vstupní pole |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce nejsou formuláře |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neposílá žádná data |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce nejsou formuláře |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Na stránce není přihlašování |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity standardní HTML tagy, validní dle W3C |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nevypisuje dynamické hlášky |