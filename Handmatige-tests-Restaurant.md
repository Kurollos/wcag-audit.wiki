*** 1. Lighthouse Accessibility Audit (DevTools)**
* Doel: Automatische beoordeling van toegankelijkheid via Chrome DevTools Lighthouse.
  Stappen:
* Open Chrome en ga naar de website.
* Open DevTools: Ctrl + Shift + I
* Dock DevTools aan de rechterkant of onderkant (via het 3-puntjes-menu → Dock side).
* Ga naar het tabblad Lighthouse:
* Gebruik Ctrl + ] of Tab om tussen tabbladen te schakelen.
* Kies:
* Category: Accessibility
* Device: Desktop of Mobile
* Start audit: Tab → Enter
* Bekijk de resultaten: noteer problemen zoals ontbrekende alt-teksten, kleurcontrast, labels, etc.


*** 2. Test van interactieve elementen**

* Doel: Controleren of alle interactieve elementen toegankelijk zijn via toetsenbord en screen reader.
* Stappen:
* Navigeer met Tab en Shift + Tab door alle interactieve elementen.
* Controleer of een focusindicator zichtbaar is.
* Activeer elementen met Enter of Spatie.
* Luister met NVDA of:
* Links een duidelijke naam hebben
* Knoppen correct worden aangekondigd
* Formuliervelden een bijbehorend label hebben
* Observaties / Resultaten:

*** 3. Test van headings**

* Doel: Controleren of de pagina een logische en hiërarchische structuur heeft.
* Stappen:
* Gebruik NVDA om naar headings te navigeren:
* H → volgende heading
* Shift + H → vorige heading
* Controleer of de volgorde logisch is (h1 → h2 → h3) en geen koppen worden overgeslagen.
* Noteer eventuele hiërarchieproblemen of ontbrekende headings.
* Observaties / Resultaten:
* [Vul hier observaties in]

*** 4. Test van landmarks**

* Doel: Controleren of de pagina landmarks gebruikt voor logische navigatie en structuur.
* Stappen:
* Open NVDA Insert + F7 → tab Landmarks
* Controleer op semantische HTML5-elementen:
* <header>
* <nav>
* <main>
* <footer>
* Controleer ARIA-rollen indien nodig: role="navigation", role="main", etc.
* Luister of de landmarks correct worden aangekondigd en of navigatie tussen landmarks logisch is.
* Observaties / Resultaten:

*** 5. Handmatige toetsenbord- en screen reader checks**

* Controleer dat alle functies bereikbaar zijn zonder muis.
* Test foutmeldingen bij formulieren of dynamische updates (modals, popups).
* Controleer dat live-regions en meldingen correct worden voorgelezen.