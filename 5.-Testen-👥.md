Voor de oba heeft Stefan door middel van Pagespeed Insights diverse pagina's getest op Performance. 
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