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
