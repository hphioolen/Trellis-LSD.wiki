Hierbij de uitleg over het overnemen van een bestaansproject op een nieuwe computer.

## Git repo kopieren
**Kopieren van de Git Repo naar je lokale folders:**. Kies voor downloaden in desktop in GitHub.com;
Kies de juiste folder (websites bijvoorbeeld);
De mapnaam van het project wordt meegekopieerd, je hoeft dus geen nieuwe map aan te maken;

## Vagrant
Terminal openen in de trellis folder (van de site) en geef het commando:  
`$ vagrant up`  
Dit kan even een paar minuten duren.

Bij het installeren van Vagrant kunnen er een aantal zaken mis gaan.
Lokaal moet je alle benodigde pakketten hebben geïnstalleerd en je moet een ssh verbinding met Github op kunnen bouwen om de bestanden van Git te kunnen downloaden.
 
Gebruik in elk geval eerst `ssh-add -K` om de ssh toe te voegen aan je sleutelhanger. Die wordt dan doorgegeven aan Kinsta, waarmee ze toegang krijgen tot Github.

## Roots/Sage theme development
Ik ga er van uit dat het geïnstalleerde thema een sage thema is. We moeten die dus gaan activeren. 
Andere terminal openen in `site/web/app/themes/themanaam`  
`$ composer install`  
`$ yarn`  
`$ yarn build`  
`$ yarn start`  

En ontwikkelen maar… 

Omdat alle plugins in de "site" map met composer zijn geïnstalleerd, hoef je geen plugins te installeren. 
Wil je een nieuwe plugin installeren? Gebruik Composer require