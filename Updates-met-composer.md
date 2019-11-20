Bij een handmatig update van een thema, gebruik je dezelfde methode als het installeren van nieuwe plugins. 

De plugins en de Wordpress installaties staan in de composer.json. Als er een ^ voor het versienummer van een plugin staat, zal composer op zoek gaan naar de laatste versie van de plugin en die gaan bijwerken. De Veranderingen worden dan in de composer.lock genoteerd.

Om de wijzigingen door te voeren op de live (KINSTA) server, moeten de bijgewerkte composer files via Git worden gepushed. Daarna kun je de normale playbook draaien en dan is de server voorzien van de laatste updates.  
`ansible-playbook deploy.yml -e env=staging -e site=reanimatieraad.nl --limit=kinsta_staging`


##Automating updates

[Dependabot](https://dependabot.com) can be used to automate updates of your Composer dependencies in Bedrock, including WordPress itself. 