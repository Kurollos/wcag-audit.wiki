**Test van landmarks**

Doel van de test:

Het doel was om te controleren of de website ARIA landmarks gebruikt. Landmarks helpen gebruikers met een screenreader om snel naar belangrijke secties te springen, zoals de banner, het hoofdgedeelte of de footer.

Werkwijze:

* Navigatie getest met D / Shift + D op het toetsenbord om naar de volgende of vorige landmark te springen.
* Ook gecontroleerd via de Elements List in NVDA om een overzicht van aanwezige landmarks te krijgen.

Observaties:

* Tijdens de test sprong NVDA bij D naar het “About Us”-gedeelte onderaan de pagina.
* Andere secties zoals “Welcome”, “Menu” en “Gallery” werden niet als landmark herkend.
* De pagina bevat dus vrijwel geen ARIA landmarks zoals banner, main of contentinfo.

Conclusie:
De beperkte aanwezigheid van landmarks bemoeilijkt het navigeren voor screenreadergebruikers, omdat zij niet snel kunnen springen naar belangrijke inhoud. Het implementeren van landmarks zou de toegankelijkheid van de website aanzienlijk verbeteren.