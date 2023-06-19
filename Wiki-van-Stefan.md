# Index 

## Analyseren

Voor het analyseren heb ik een miro bord aangemaakt waarin we bespraken wie welke rol op zich nam en zo een duidelijk overzicht kregen hoe we het samenwerken deze sprint aan wilden pakken. 

Ik nam zelf de rollen van testen en het beheren van onze media kanalen op mij. Pull requesten wou ik graag verantwoordelijk voor zijn om merge conflicten zo veel mogelijk voorkomen. Het testen van performance en het documenteren daarvan regelde ik ook om zo een inzichtelijk beeld te krijgen waar verbetering zou kunnen worden toegepast.

Tevens maakten we regels om met elkaar rekening te houden. Bijvoorbeeld het aanwezig zijn op collegedagen en religieuzen redenen. Zoals Eid op vrijdag 21 april. Het handhaven van die afspraken is goed gelukt.

<img width="960" alt="Schermafbeelding 2023-06-19 om 00 48 54" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/968cc7c0-7c0b-4fd6-b6ac-510565801877">

<img width="788" alt="Schermafbeelding 2023-05-11 om 12 30 21" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/5184495d-123e-4506-bca7-508134fff25a">

[Bekijk het miro bord](https://miro.com/app/board/uXjVMSEcTuc=/)

## Ontwerpen

Voor het ontwerpen heb ik binnen ons gezamelijke figma bestand een aantal opzetjes gemaakt voor de header. 
Op verschillende formaten en varianten met bijvoorbeeld een zoekbalk erin verwerkt. 

<img width="835" alt="Schermafbeelding 2023-05-11 om 12 48 02" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/e1335148-c5a2-4530-aed3-71db415b53d1">

<img width="545" alt="Schermafbeelding 2023-05-11 om 12 48 11" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/4f569763-9e96-4613-be27-5c1331aa4f1d">

<img width="370" alt="Schermafbeelding 2023-05-11 om 12 48 32" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/31e124e0-e7ea-4dbd-80be-c544e20c6585">

Ook heb ik verschillende schetsen opgezet voor de detailpagina en reserveringspagina. 

<img width="544" alt="Schermafbeelding 2023-05-11 om 12 55 00" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/640ff65a-25b5-418b-9686-93e71579285d">

<img width="571" alt="Schermafbeelding 2023-05-11 om 12 54 55" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/e61aaf51-1fb2-4c9f-b5ac-aa32de6e1b0e">

## Bouwen

Het bouwen heeft het grootste aandeel van dit project. Ik was verantwoordelijk voor een aantal pagina's:
* Detailpagina (/item)
* Reserveringspagina (/reserveren)
* Vestigingen (/vestigingen)

### detailpagina

De detailpagina bevat een afbeelding van het boek, een aantal details en een samenvatting waar het boek overgaat. 
Onderaan staat een link waar het boek/exemplaar gereserveerd kan worden. Op de detailpagina heb ik voor de layout geen gebruik gemaakt van flexbox maar van grid:

```css
.item {
    display: grid;
    grid-template-columns: 1fr;
    padding: var(--u-default);
}

@media (min-width: 35em) {
    .item {
        grid-template-columns: 3fr 5fr;
    }
}

```

Eerst werd ik niet heel warm van binnen over het feit dat een mens bepaald hoe een layout eruit moet zien in een browser waar die geen controle over heeft, maar het bewees het tegendeel. Ik ben erg enthousiast geworden om het vaker te gaan gebruiken. Het is wel een fijne manier zo blijkt.

<img width="960" alt="Schermafbeelding 2023-05-11 om 13 50 52" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/d0cc6f64-1324-4a45-abca-3134773bf806">

### Reserveringspagina

De reserveringspagina biedt de functie om een reservering te plaatsen op de API. De gebruiker hoeft zelf alleen de datum van afhalen in te vullen en de voornaam. Het id van het exemplaar wordt onder water meegestuurd naar de API hoeft verder niets aan te pas te komen. Na het reserveren wordt de gebruiker doorgestuurd naar een succes pagina.

```html

<form class="form-reservate" action="/reserveren" method="post">
  <fieldset>
    <legend>Persoonlijke gegevens</legend>
      <pre>
        <label for="obaId" hidden>oba ID nummer</label>
	  <input
            required
            hidden
            id="obaId"
            type="text"
            name="obaId"
            value="<%= results[0].id %>"/>
       </pre>
       <label for="userName">Wat is uw voornaam?</label>
         <input required id="userName" type="text" name="userName"
          value="<%= locals.reservations?.userName ?? '' %>" />
       <label for="date">Wanneer wilt u een boek lenen?</label>
        <input required id="date" type="date" name="date" value="<%= locals.reservations?.date ?? '' %>" />
      <button class="form-button-submit" type="submit" value="reserveren">
        reserveren
      </button>
    </fieldset>
  </form>
```

<img width="960" alt="Schermafbeelding 2023-05-11 om 13 53 19" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/36d87ce5-eab5-4d76-95ff-3de782313f67">

<img width="960" alt="Schermafbeelding 2023-05-11 om 13 59 24" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/138c8e2b-f9fa-4f35-b615-1080c24784eb">

### Vestigingen

Ook heb ik een pagina gebouwd die een overzicht biedt van alle oba vestigingen in Amsterdam. Ook voor deze pagina heb ik gebruik gemaakt van `display: grid`:

Op mobiel:
```css
    display: grid;
    grid-template-columns: 1fr;
    grid-template-rows: 1fr;
```
Op grotere schermen:
```css
@media (min-width: 30em) {
    .locations {
        grid-template-columns: 1fr 1fr;
        grid-template-rows: 1.5fr;
    }
}

@media (min-width: 48em) {
    .locations {
        grid-template-columns: 1fr 1fr 1fr;
        grid-template-rows: 1.5fr;
    }
}

@media (min-width: 64em) {
    .locations {
        width: 60.75em;
        grid-template-columns: 1fr 1fr 1fr 1fr;
        grid-template-rows: 1.5fr;
    }
}
```

<img width="960" alt="Schermafbeelding 2023-05-11 om 14 01 53" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/3d81ee19-ab40-4f55-89df-510b19dc32f7">

## Integreren

Voor het correct uploaden van onze code was ik verantwoordelijk voor het mergen en de pull request van iedereen. 

<img width="487" alt="Schermafbeelding 2023-05-11 om 14 19 38" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/979b89bb-a9db-493d-bb19-83f81cbf4b9c">

## Testen

Voor de oba heb ik door middel van Pagespeed Insights diverse pagina's getest op Performance. 
De pagina die werden getest waren de index, de detailpagina van een exemplaar, de reguliere reserveringspagina en de overzichtspagina van alle vestigingen. 

### Index

Voor de index pagina gaf die een relatief lage score op mobiel. De vertraging komt voornamelijk door de grote afbeeldingen die worden ingeladen. Gebruik van responsive images kan al een verschil maken.

<img width="540" alt="Schermafbeelding 2023-05-10 om 10 17 07" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/ddc8947b-ae02-446c-b3f3-e27b252bd5ff">

Op desktop gaf die al een hogere score, maar ook hier kan het gebruik van responsive images geen kwaad. Opvallend was dat van beide resultaten de Cumulative Layout Shift (CLS) hoog was. Verspringende foto's komt nauwlijks voor en dat was goed nieuws. 

<img width="540" alt="Schermafbeelding 2023-05-10 om 10 20 44" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/89710bf5-8706-402c-a68e-38ed30419021">

https://pagespeed.web.dev/analysis/https-uninterested-shirt-seal-cyclic-app/rd06hsi0j7?form_factor=mobile

https://pagespeed.web.dev/analysis/https-uninterested-shirt-seal-cyclic-app/q8r8o7cv4j?form_factor=desktop 

### Item (detailpagina)

De detailpagina op mobiel scoorde best goed. De enige metrics die het moreel omlaag haalde was de First Content Paint (FCP). Die behaalde een tijdvertraging van 4 seconden. Op desktop was deze 0,9 seconden waarbij alleen op mobiel de boosdoener was. Ook hier kan responsive images een verschil maken om de WebP afbeeldingen in te laden en het balast te verminderen. 

Resultaten op mobiel

<img width="540" alt="Schermafbeelding 2023-05-10 om 10 39 52" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/2d946112-d9a1-4917-8af9-eb579504024d">

Resultaten op desktop

<img width="540" alt="Schermafbeelding 2023-05-10 om 11 00 26" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/1388dbd5-5e08-46a3-acde-f4b57a2d8631">

https://pagespeed.web.dev/analysis/https-uninterested-shirt-seal-cyclic-app-item/rjcsi4hqct?form_factor=mobile 

https://pagespeed.web.dev/analysis/https-uninterested-shirt-seal-cyclic-app-item/rjcsi4hqct?form_factor=desktop 

### Reserveringspagina

De reserveringspagina bevat dezelfde content als de detailpagina 's die de laadtijd beïnvloed.  

<img width="540" alt="Schermafbeelding 2023-05-10 om 11 03 35" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/fd877c87-8540-4844-9f4f-a67bfdff3233">

<img width="540" alt="Schermafbeelding 2023-05-10 om 11 03 53" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/ce180372-f9d4-4f44-ac44-54e4632c05d1">

De score op mobiel:

https://pagespeed.web.dev/analysis/https-uninterested-shirt-seal-cyclic-app-reserveren/dp0byh94az?form_factor=mobile 

De score op desktop:

https://pagespeed.web.dev/analysis/https-uninterested-shirt-seal-cyclic-app-reserveren/dp0byh94az?form_factor=desktop 

### Vestigingenpagina

De vestigingenpagina bevat veel afbeeldingen die potentieel veel vertraging kunnen veroorzaken. Integendeel, de scores van deze pagina waren uitstekend! Op mobiel een resultaat van 99 en op desktop 98. Wat wij niet begrijpen was het volgende: de potentiele besparing van het leveren van de moderne afbeeldingsindeling kan oplopen tot 9 seconden terwijl de score wel 99 is.

Resultaat mobiel:

<img width="540" alt="Schermafbeelding 2023-05-10 om 12 43 18" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/d86a30ae-4d7c-4cc2-b70e-35d2e668e88f">

Resultaat desktop:

<img width="540" alt="Schermafbeelding 2023-05-10 om 12 43 14" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/07aff4e9-0c3c-46b2-b8a1-224449ccd870">

https://pagespeed.web.dev/analysis/https-uninterested-shirt-seal-cyclic-app-vestigingen/rtuirf2ghy?form_factor=mobile 

https://pagespeed.web.dev/analysis/https-uninterested-shirt-seal-cyclic-app-vestigingen/rtuirf2ghy?form_factor=desktop 