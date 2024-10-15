![Schermopname (12)](https://github.com/user-attachments/assets/95724f54-fe72-42bb-b0ac-80845de2358c)
Ik heb de website van mijn vaders werk bekeken.

# Lighthouse

Het volgende heb ik allemaal gevonden:
## problemen
* Background and foreground colors do not have a sufficient contrast ratio.
Het contrast tussen de voor- en achtergrond is zwak. 
Dit is op te lossen door kleuren te gebruiken volgens het kleurensysteem.
* Document doesn't have a <title> element
Het document heeft geen titel, dit kan impact hebben op de zoekmachineoptimalisatie, dan weet google niet wat de inhoud is van de pagina. 
Dit kan je op lossen door een titel te geven die precies zegt wat er te vinden is op die pagina waardoor mensen het makkelijker kunnen vinden.
* Image elements have [alt] attributes that are redundant text.
Onduidelijk wat de img is op basis van de text die in alt staat. 
Dit is op te lossen door gewoon goed te beschrijven wat er op een plaatje te zien is in de alt, alsof je blind bent en iemand het door text toch precies voor zich kan zien.
* Touch targets do not have sufficient size or spacing.
Dit betekend dat er knoppen of links te dicht bij elkaar staan waardoor het op telefoon moeilijker is om de juiste knop te drukken. 
Dit is op te lossen door simpelweg de knoppen en links verder uit elkaar te halen door bijvoorbeeld een kleinere gap, waardoor je op je telefoon met je vinger wel goed specefieke knoppen kan drukken zonder perongelijk een andere in te drukken.
* Heading elements are not in a sequentially-descending order
De volgorde van H1, H2, H3 entc, zijn niet op volgorde. 
Dit kan je oplossen door de code te kopieren van bijvoorbeeld het H3 element en die onder het H2 element te zetten.

## Goede uitkomsten
Hier een paar voorbeelden van goede uitkomsten:

* Lists contain only ```<li>``` elements and script supporting elements ```<script>``` and ```<template>```.
* List items ```<li>``` are contained within ```<ul>```, ```<ol>``` or ```<menu>``` parent elements.
* ```<html>``` element has a ```[lang]``` attribute.
* ```[aria-hidden="true"]``` elements do not contain focusable descendents.

# Manually Check

* Interactive controls are keyboard focusable
Met tab kan je alle links en buttons gebruiken.
* Interactive elements indicate their purpose and state
Een screen reader werkt goed totdat hij bij een bepaalde sectie kwam waar 5 verschillende stappen staan die elk naar een andere pagina leiden. De zinnen bevatten per woord een los a'tje waardoor alles los word uitgesproken. Heel dom hoe ze dat hebben gedaan.
* The page has a logical tab order
Dat is het zeker, je krijgt eerst belangrijke dingen om te navigeren en daarna kom je bij dingen als bijvoorbeeld links en buttons die minder belangrijk zijn.
* Visual order on the page follows DOM order
Ja dat doet het, bij het tabben word steeds alles in goede volgorde gehighlight.
* User focus is not accidentally trapped in a region
Overal waar je komt op de website kan je gemakkelijk uit tabben.
* The user's focus is directed to new content added to the page
Nee, als je op Formulieren drukt, dan klapt er een menu uit maar blijf je met je screenreader nog steeds op Formulieren en niet automatisch op de nieuwe content.
* HTML5 landmark elements are used to improve navigation
Ja de belangrijkste elementen staan in dingen als ```<header>```, ```<nav>```, ```<main>```, ```<footer>```.
* Offscreen content is hidden from assistive technology
Dingen die onzichtbaar zijn worden zover ik heb getest neit uitgesproken door de screenreader.
* Custom controls have associated labels
* Custom controls have ARIA roles
Er word niet gebruik gemaakt van roles waardoor je dingen als je blind bent niet ff snel kan skippen.