Trellis is een compleet platform die het lokaal mogelijk maakt om te ontwikkelen en met 1 commando de site te kunnen publiceren. Hierbij worden dan alle moderne middelen ingezet om plugins te beheren en componenten te gebruiken. 

Publiceren van een website op de Kinsta server gebeurt dan met 1 commando dat de complete versie van de site van de lokale omgeving naar de live of staging omgeving kan plaatsen.

Het commando dat we op de (staging)kinsta server gebruiken is:  
`ansible-playbook deploy.yml -e env=staging -e site=voorbeeld.nl --limit=kinsta_staging`

Live voorbeeld:  
`ansible-playbook deploy.yml -e env=production -e site=odnzkg.nl --limit=kinsta_production`

* [Bestaande omgeving overnemen](https://github.com/hphioolen/Trellis-LSD/wiki/Bestaande-omgeving-overnemen-op-lokale-computer)
* [Nieuwe omgeving: Lokaal](https://github.com/hphioolen/Trellis-LSD/wiki/Nieuwe-omgeving:-Lokaal)

Aanvullende informatie kan worden gevonden op de pagina's van Trellis en Kinsta:

[https://kinsta.com/blog/bedrock-trellis/](https://kinsta.com/blog/bedrock-trellis/)  
[https://roots.io/guides/deploying-to-kinsta-with-trellis/](https://roots.io/guides/deploying-to-kinsta-with-trellis/)