# Osobní stránka
https://beran4-2.github.io/OsobniStranka/
## Media rules

| Pravidlo | Větev | Co se mění a proč |
| :--- | :--- | :--- |
| `@media (min-width: 40em / 60em / 80em)` | `feature/sirka` | Navigace se od střední šířky srovná do řádku a karty projektů do dvou až tří sloupců, aby se stránka přizpůsobila různým displejům bez vodorovného posuvníku. |
| `@media (prefers-color-scheme: dark)` | `feature/tmavy-rezim` | Přepne barevné proměnné i systémové posuvníky (`color-scheme`) do tmavých odstínů, aby stránka neoslňovala při práci v tmavém prostředí. |
| `@media (prefers-contrast: more)` | `feature/vyssi-kontrast` | Nastaví maximální kontrast barev (úroveň WCAG AAA), odstraní přechody, zvýrazní okraje karet a podtrhne odkazy pro lepší čitelnost při s   labším zraku. |
| `@media (prefers-reduced-motion: reduce)` | `feature/omezeny-pohyb` | Vypne animaci karet, přechody odkazů a plynulé rolování stránky, aby pohyb na obrazovce nezpůsoboval nevolnost citlivým uživatelům. |
| `@media (prefers-reduced-transparency: reduce)` | `feature/pruhlednost` | Nahradí poloprůhledné pozadí a rozostření karet (`backdrop-filter`) jednolitou plnou barvou, aby prosvítající pozadí nezhoršovalo čitelnost textu. |
| `@media (forced-colors: active)` | `feature/vynucene-barvy` | Nastaví výrazné okraje karet, tlačítek a fokusu (`outline`) pomocí systémových barev, protože v režimu vysokého kontrastu mizí stíny. |
| `@media (prefers-color-scheme: dark) and (prefers-contrast: more)` | `feature/vyssi-kontrast` | Kombinuje čistě černé pozadí s bílým textem, aby zapnutí vyššího kontrastu nepřepsalo tmavý režim zpět na světlý. |