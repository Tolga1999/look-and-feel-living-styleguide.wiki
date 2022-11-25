# Development Lifecycle
Een interface audit gedaan en hieruit een interface inventory gemaakt met Figma: 
https://www.figma.com/file/YYhRWz2fLnezRtim56ZySq/Buurtcampus?node-id=1%3A2&t=GYqlJVvwHTxaRiGe-0

## Analyseren
We hebben de opdracht gekregen om een living styleguide te maken voor Buurtcampus Oost. Een living styleguide biedt consistentie tussen merkuitingen, het is een referentiekader voor je team en nieuwe ontwerpers/developers kunnen sneller aan de slag met een goede merkreferentie. We hebben eerst een introductie workshop gekregen over living styleguides, na de workshop zijn we aan de gang gegaan met deze deeltaak.

## Ontwerpen
We hebben als team besproken hoe we de website voor de living styleguide wilden opdelen, zo kwam ik en een aantal teamleden met het idee om een one page te maken met een vaste navigatie aan de linkerkant van de pagina, Ralph heeft voor ons de ontwerpen daarna geschetst. Wij hebben uiteindelijk gekozen voor de eerste foto als onze oplossing.

_Hieronder de schetsen van de verschillende ideeën:_

<img src="https://user-images.githubusercontent.com/112855878/203876307-cdf52717-f1ae-46d7-9b35-30accab70a85.png" width="22.5%">
<img src="https://user-images.githubusercontent.com/112855878/203876365-c25eea9d-8d28-4bda-a8e9-ab427253d500.png" width="22.5%">
<img src="https://user-images.githubusercontent.com/112855878/203876407-baa5514b-bb9e-4d87-8128-7faeadffc38a.png" width="22.5%">
<img src="https://user-images.githubusercontent.com/112855878/203876463-42737738-15e5-42c8-a1cc-9b275658fca7.png" width="22.5%">

## Bouwen
Ik kreeg de opdracht om het "opzetje" van de living styleguide te maken voor mijn teamgenoten, ik heb een eerste versie gemaakt en dit gepushed in 2-3 uurtjes. Dit heb ik snel gedaan zodat mijn teamgenoten het opzetje konden pullen en aan de slag konden met zijn/haar eigen opdracht. Ik heb een fixed navigation rechts met buttons die naar de headers scrollen met een "smooth" behavior, de website is een one page geworden.

_Hieronder versie 0.5:_

<img src="https://user-images.githubusercontent.com/112855878/203958049-44c13a85-ea5a-4aa2-a6c6-dcf38dd9b585.png" width="75%">

_Hieronder code van de "smooth behavior":_
``` CSS
html {
  /* padding-top toegevoegd door de fixed header (het valt er anders achter) */
  scroll-padding-top: 13vh;
  scroll-behavior: smooth;
}
```

_Hieronder code van de fixed navigatie pagina:_
``` CSS
header {
  display: flex;
  flex-direction: column;
  align-items: center;
  position: fixed;
  background-color: #333467;
  width: 20%;
  height: 100%;
  border-right: #F26F21 solid 5px;
  padding-top: 50px;
  color: white;
}

nav li {
  list-style-type: none;
  padding-top: 1vh;
}
 
nav li a {
  font-size: 1rem;
  text-decoration: none;
  color: #ffffff;
  font-weight: light;
  align-self: flex-start;
  display: block;
  padding: 10px 60px 10px 10px;
}
 
.active {
  color: white;
  background-color: #9191ae;
  border-radius: 5px;
}
```

Na versie 0.5 heeft Rosa mij geholpen met de nieuwe design van versie 1.0. 

_Hieronder een foto van versie 1.0:_

<img src="https://user-images.githubusercontent.com/112855878/203959469-f95cbf34-e563-40f7-844b-4da7d4159ae7.png" width="75%">

## Integreren
De website staat live en is te bekijken via Github pages, link naar de website: [Buurtcampus Oost Living Styleguide](https://tolga1999.github.io/look-and-feel-living-styleguide/). Wij hebben gewerkt met Github en branches tijdens deze opdracht, wat heel handig bleek met een groep van 11 mensen. Zo hebben we branches gemaakt, pull requesten gedaan en merge conflicten opgelost. Het kostte wat tijd om de integratiefase toe te passen maar in het algemeen ging het wel goed.

## Testen
Na de integratie is de website live getest en ook gepresenteerd aan onze opdrachtgever van Buurtcampus Oost.

# Hoe vond ik het gaan?
## Wat ging goed
Iedereen heeft lekker gewerkt aan zijn eigen taken en ook grotendeels opgeleverd. Al mijn teamgenoten waren bereid om meer te leren over Github zelf, uitgelegd door mij (over pushen, pullen, branches maken en pullrequesten). Wij hebben als team een mooie website gemaakt dat "deels" te gebruiken is.

## Wat kon beter
Code conventies waren een MUST, dit hebben wij niet gedaan. We kregen hierdoor problemen zoals (verschillende manieren van classes schrijven, inline CSS, dubbele code). Ik moest als "merger" meer strict zijn met de pull requesten, afspraken maken zoals "ik merge het niet als de code conventies niet toegepast zijn".

Verdere punten wat ik niet fijn vond:

- te grote groep (11 leden)
- het werd soms een beetje chaotisch
- te simpel nagedacht over de opdracht, het is heel moeilijk om een bruikbaar en correcte living styleguide te maken