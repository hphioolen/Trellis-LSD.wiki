Als je een nieuwe omgeving opzet, moet je de hele installatie cyclus uitvoeren. Hiervoor zijn een aantal stappen nodig in Trellis, Bedrock en Roots.

Trellis
Daarna is het in elk geval nodig om via Trellis en Bedrock een site te installeren en die dus te publiceren naar Git:

1. Open Github en maak een nieuwe repo
1. Download de repo (kan gewoon leeg blijven ) naar je lokale omgeving (set up in desktop*);
1. Installeer Trellis (in de locale omgeving)

* ik kopieer deze allen in een folder “websites” zodat alles netjes bij elkaar staat.

## Trellis installeren volgens:
[https://roots.io/trellis/docs/installing-trellis/](https://roots.io/trellis/docs/installing-trellis/)

Aanpassen: open “trellis” folder in de terminal

## Sites inrichten
https://roots.io/trellis/docs/wordpress-sites/
Begin minimaal met het inrichten van de development omgeving. 

Het gaat hier om de map “group_vars” in de nieuwe trellis folder.
	- vault.yml
	- wordpress_sites.yml

Voor deployment moeten hier ook de sites worden ingericht volgens:
[https://kinsta.com/blog/bedrock-trellis/](https://kinsta.com/blog/bedrock-trellis/).  
Je kunt zowel de staging als de live omgeving in die variabelen kwijt. 

Na het installeren van Trellis, open je de “trellis” folder in de terminal, voer uit:  
`$ vagrant up`  
5-10 min wachten (ongeveer). Klaar!
Er wordt wel 1 of 2 keer interactie gevraagd (hostfile moet worden aangepast).

Lokaal draait het nu.

Moet je iets veranderen in de vault of wordpress_sites (bijvoorbeeld als er iets mis is gegaan in de instellingen)? Gebruik dan  
`vagrant reload --provision`

