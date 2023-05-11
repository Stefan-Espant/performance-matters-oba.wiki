# Index 

## Analyseren

Voor het analyseren heb ik een miro bord aangemaakt waarin we bespraken wie welke rol op zich nam en zo een duidelijk overzicht kregen hoe we het samenwerken deze sprint aan wilden pakken. 

Ik nam zelf de rollen van testen en het beheren van onze media kanalen op mij. Pull requesten wou ik graag verantwoordelijk voor zijn om merge conflicten zo veel mogelijk voorkomen. Het testen van performance en het documenteren daarvan regelde ik ook om zo een inzichtelijk beeld te krijgen waar verbetering zou kunnen worden toegepast.

Tevens maakten we regels om met elkaar rekening te houden. Bijvoorbeeld het aanwezig zijn op collegedagen en religieuzen redenen. Zoals Eid op vrijdag 21 april. Het handhaven van die afspraken is goed gelukt.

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
Onderaan staat een link waar het boek/exemplaar gereserveerd kan worden.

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

Ook heb ik een pagina gebouwd die een overzicht biedt van alle oba vestigingen in Amsterdam 

<img width="960" alt="Schermafbeelding 2023-05-11 om 14 01 53" src="https://github.com/Stefan-Espant/performance-matters-oba/assets/89298385/3d81ee19-ab40-4f55-89df-510b19dc32f7">

## Integreren



## Testen