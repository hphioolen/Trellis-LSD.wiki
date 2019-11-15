De grootste aanpassingen zijn het installeren van plugins op de site. De openbare plugins (op wp) zijn altijd met composer te installeren, want dat is verplicht vanuit WP.

Betaalde plugins, zoals ACF, Deliciousbrains en anderen kunnen niet altijd met Composer worden geinstalleerd. Dan moet die met de hand of via instructie. 
### plugins:
* [ACF met Composer](https://roots.io/guides/acf-pro-as-a-composer-dependency-with-encrypted-license-key/)
* [WP-Migrate Pro Composer](https://deliciousbrains.com/wp-migrate-db-pro/doc/installing-via-composer/)

Voorbeeld al in Omgevingsdienst.
Voordeel is dat deze intallaties rekening houden met het installeren van de sleutels, zodat je die niet meer hoeft op te zoeken.

Na het installeren met de hand (dan pas je dus het composer.json bestand aan) moet je “composer update” als opdracht geven in de “site” folder. Dan werkt Trellis namelijk de bestanden bij en worden de pakketten op de juiste plekken neergezet. 

Let op dat de Key van ACF (en GF) in .env bestand staat en de “auth” van de Delicious brains api in “auth.json”. Mogelijk zou het WW van Delicious brains ook nog mee kunnen, maar daar hebben zij geen doc. van, dus moet je die toch toevoegen met de hand.

**Gravity Forms**  
Maar dat is een patch bedacht door een gebruiker. GF wil dat je de installatie uitvoerd met WP_CLI. Hiervoor hebben ze een plugin gemaakt die we kunnen installeren en dan kun je het beheer van van alles met CLI regelen. Voordeel kan dan weer zijn, dat je dan ook formulieren die je maakt kunt kopieren over verschillende sites:

[Gravity forms artikel om met WP_Cli te installeren](https://docs.gravityforms.com/category/add-ons-gravity-forms/wp-cli-add-on/?_ga=2.86235664.925199853.1567781675-1854734236.1567781675)

