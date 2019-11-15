Database WP DB Admin pro
Nu neem ik in de bedrock standaard WP_DB_ADMIN_PRO op. Hierdoor kunnen we gelijk aan de slag met het kopiëren van de database. Maar dat moet dus wel handmatig. Het opslaan van de DBase op de github server kan handig zijn (maar niet veilig).

De installatie werkt nu in principe prima met een push. Je hebt geen verschillen. wp_ Multisite wordt ondersteund en uiteraard ook Media files. Hierdoor blijft een en ander mooi in elkaar overlopen. Met meerdere installaties op locale omgevingen moeten we wel uitkijken welke database op een gegeven moment naar de live server wordt gezet… daar kunnen nu de grootste verschillen in ontstaan!

## Procedure nu gevolgd:
Zolang je lokaal aan het ontwikkelen bent, is het makkelijk om bestanden en afbeeldingen lokaal te gebruiken als voorbeelden. Als er al content beschikbaar is gebruik je die uiteraard bij het ontwikkelen. Hierdoor is het makkelijk om de eerste "echte" staging deploy uit te voeren en de lokale database te importeren in de staging omgeving. Vanaf het moment dat de echte data gevuld wordt op de site, mag dat natuurlijk nooit meer.

Zolang er echter nog ontwikkeld wordt op meerdere machines, moet je dus ook een procedure hanteren: welke database wordt er op de ontwikkelomgevingen gebruikt. De LeadDeveloper is degene met de "master" op zijn lokale machine, de andere developers gebruiken de pull van de staging en mogen zelf niet pushen naar de staging. 

**Hoofd ontwikkelomgeving: **  
Computer van HP -> push naar staging om die gelijk te houden met lokale installatie.  
**Alternatieve ontwikkelomgeving: **  
Pull van staging af naar Laptop van HP om elders te kunnen ontwikkelen…

Oplossen / procedure voor maken:
Je moet je nu afvragen of je een push MAG doen naar de staging server vanaf een andere machine dan de “hoofd ontwikkel omgeving” 
