**Test van interactieve elementen**

Ik heb de saint morris website getest met het toetsenbord en met NVDA.

**Headings**
   * Welcome wordt door NVDA aangekondigd als heading niveau 1.
   * Menu, Gallery, Contact en About us worden als heading niveau 2 aangekondigd.
   * Dit lijkt een correcte hiërarchie, maar sommige headings kunnen visueel zijn opgemaakt.

**Navigatie**
  * Met H / Shift + H kon ik tussen de headings springen.
  * Bij teruggaan met Shift + H moest ik soms dubbel drukken om het vorige element te bereiken.
  * Navigatie met toetsenbord alleen werkt, maar is niet volledig logisch door ontbrekende semantische structuur.

**Landmarks:**
   * NVDA sprong met D alleen naar het “About Us”-gedeelte onderaan.
   * De rest van de pagina wordt niet als landmark herkend, dus er zijn geen ARIA landmarks (banner, main, contentinfo) aanwezig.
   * Dit beperkt de navigatie voor screenreadergebruikers.

Conclusie:
De pagina heeft een gedeeltelijke heading-hiërarchie, maar mist officiële landmarks en mogelijk echte semantische headings. Hierdoor is navigatie met toetsenbord en screenreader niet volledig efficiënt of overzichtelijk.