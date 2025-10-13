**1. Lighthouse Accessibility Audit (DevTools)**

Het doel van deze stap is om een automatische beoordeling van de toegankelijkheid van de website uit te voeren met Chrome DevTools Lighthouse. Open eerst Chrome en ga naar de website die je wilt testen. Open vervolgens DevTools door tegelijkertijd Ctrl + Shift + I te drukken. Dock DevTools aan de rechterkant of onderkant van het scherm via het 3-puntjes-menu door Dock side te kiezen. Ga daarna naar het tabblad Lighthouse. Gebruik Ctrl + ] of de Tab-toets om tussen tabbladen te schakelen. Selecteer de categorie Accessibility en kies het apparaattype, bijvoorbeeld Desktop of Mobile. Start de audit door te navigeren met Tab en Enter. Bekijk vervolgens de resultaten en noteer problemen zoals ontbrekende alt-teksten, onvoldoende kleurcontrast of ontbrekende labels.

**2. Test van interactieve elementen**

Het doel van deze stap is om te controleren of alle interactieve elementen toegankelijk zijn via toetsenbord en screen reader. Navigeer door de website met Tab en Shift + Tab om alle interactieve elementen te bereiken. Controleer of elk element een duidelijke focusindicator heeft. Activeer de elementen met Enter of Spatie. Luister met NVDA of de links een duidelijke naam hebben, knoppen correct worden aangekondigd en formuliervelden een bijbehorend label hebben. Noteer je observaties en resultaten van deze controles.

**3. Test van headings**

Het doel is om te controleren of de pagina een logische en hiërarchische structuur heeft met correcte headings. Gebruik NVDA om door de headings te navigeren: druk op H om naar de volgende heading te gaan en Shift + H om terug te gaan. Controleer of de volgorde van headings logisch is, bijvoorbeeld van h1 naar h2 naar h3, en dat er geen koppen worden overgeslagen. Noteer eventuele hiërarchieproblemen of ontbrekende headings, evenals je observaties en resultaten.

**4. Test van landmarks**

Het doel van deze stap is om te controleren of de pagina landmarks gebruikt voor een logische navigatie en structuur. Open de lijst met landmarks in NVDA door Insert + F7 te gebruiken en ga naar de tab Landmarks. Controleer of de pagina gebruikmaakt van semantische HTML5-elementen zoals header, nav, main en footer. Controleer daarnaast ARIA-rollen indien nodig, zoals role="navigation" of role="main". Luister of de landmarks correct worden aangekondigd en of de navigatie tussen landmarks logisch verloopt. Noteer je observaties en resultaten.

**5. Handmatige toetsenbord- en screen reader checks**

Controleer dat alle functies van de website bereikbaar zijn zonder muis. Test foutmeldingen bij formulieren en dynamische updates zoals modals of popups, en controleer of live-regions en meldingen correct worden voorgelezen door de screen reader. Noteer eventuele problemen die tijdens deze handmatige controles opvallen.