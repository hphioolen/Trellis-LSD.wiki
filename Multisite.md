MULTISITE 

https://roots.io/trellis/docs/multisite/

Pas de bestanden aan zoals omschreven.
In Bedrock geef je aan (in de config) dat het een multisite omgeving betreft. 
In Vagrant Group vars wordpress sites, doe je dat ook. 

Als je gebruik maakt van subdomeinen, maak gebruik van vagrant landrush. Hierin kun je nieuwe domeinen toevoegen aan de dns. Je moet een vagrant commando uitvoeren om die uit te laten voeren. 

Vagrant landrush set ‘store1.example.test’, ‘195.16.8.50.5’

Vagrant landrush ls 
Voor een lijst

Vagrant landrush rm ‘store1.example.test’, ‘195.16.8.50.5’
Voor het verwijderen

Nu is dat subdomein bereikbaar op je locale machine en werkt de multisite omgeving ook daadwerkelijk zoals verwacht. 

Ervaring:
Bij het veranderen van een site van single naar mulitsite en na het installeren van landrush:
Vagrant provision werkt niet. 
Vagrant reload –provision (het herladen van de VM) werkt ook niet. Kan het domein niet vinden in “domain_current_site”

Het lijkt er op dat dit een instelling is die niet goed gaat omdat het een bestaande WP Website is? Mogelijk is dit te herstellen, maar het lijkt er op dat er een nieuwe WP geïnstalleerd moet worden met aanpassingen in de Database tabellen. 

Bij het instellen van de multisite op bedrock moet OOK insgesteld worden dat je subdomeinen wil gebruiken. Dus en in trellis en in bedrock!



Bij het installeren van de multisite omgeving op de staging server, lopen verschillende mensen tegen het probleem aan dat ik ook heb gehad: 
https://github.com/roots/trellis/issues/1025

De omschrijving hier is dat je precies de stappen moet uitvoeren. Het lijkt niet altijd even duidelijk wat er bedoeld wordt, maar de beste oplossing tot nu toe is het installeren van een compleet nieuwe omgeving, waarbij je precies de instructies volgt. 

De installatie van een nieuwe omgeving kan dan het beste door het installeren van de complete omgeving in een lege environment. Op het moment dat je dan de (live of staging) site bezoekt, zie je de start pagina van WP. Geef dan in SSH!! De opdracht om multisite te installeren. Daarna zou het moeten werken. 

wp core multisite-install --title="Omgevingsdienst" --admin_user="Indrukwekkend" --admin_password="Super802" --admin_email="hans-peter@indrukwekkend.nl"


Lukt dat niet (na een nieuwe deploy bijv. de melding dat er op 2 manieren een multisite is gedeclareerd), dan moet de oplossing zijn om in het bestand bedoeld hierboven de multisite instellingen aan te passen. 
