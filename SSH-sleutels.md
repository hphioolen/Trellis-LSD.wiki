Github
Een belangrijk onderdeel van het deployment proces is het bijhouden van verschillende versies van de site en die, in geval van nood, te kunnen herstellen. Daarbij kan dan gebruik gemaakt worden van verschillende “branches”. Het begint daarom met het kunnen communiceren met Github. Daarom moeten we eerst een “SSH sleutel” aanmaken, die stelt ons in staat om te kunnen communiceren met het Git platform. 

## Github instellen:
1.	SSH sleutel in je Mac en Git (5 min)
Installatie van een SSH sleutel in je Git account, anders kun je niet altijd kopiëren en schrijven naar Git:

[https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)

`pbcopy < ~/.ssh/id_rsa.pub`

In ieder geval de eerste keer, maar mogelijk altijd, moet je nu de sleutel nog toevoegen aan je keychain, om ervoor te zorgen dat je sleutel wordt doorgegeven aan de server van Kinsta. Om daar lokaal rechten te hebben om de site te downloaden van Git. 

`ssh-add -K`

De ervaring leert dat je dit vaker moet doen. Vanuit een nieuw (of opnieuw gestart) Trellis pad, moet je de sleutel weer toevoegen (aan dat pad?). 
De sleutel wordt als het ware “doorgegeven” aan de Kinsta server zodat we daar ook alle bestanden van Git kunnen halen. 

## 2. SSH op KINSTA

Je moet nu in Kinsta instellen dat je computer zonder wachtwoord met de SSH server mag communiceren. Dit doe je door dezelfde sleutel toe te voegen aan je Kinsta Dashboard.Dat kan vrij makkelijk, lees ook op:
[https://kinsta.com/knowledgebase/connect-to-ssh/#add-ssh-keys-mykinsta](https://kinsta.com/knowledgebase/connect-to-ssh/#add-ssh-keys-mykinsta)
 
In het Kinsta dashboard staat onder “site/info” de connectie die je moet maken met d SSH server. Door in terminal direct dat pad (met poortnummer) in te voeren kun je controleren of je nu met SSH & certificaat kunt communiceren. Als je nu niet wordt gevraagd om een wachtwoord, heb je toegang.  

Als je dat pad invult, met dezelfde key die ik heb aangemaakt voor Git, dan kan ik connectie maken met Kinsta. 

Elke Site heeft zijn eigen toegang en eigen poort die staat in de info van de site. 

[https://kinsta.com/blog/bedrock-trellis/](https://kinsta.com/blog/bedrock-trellis/)
[https://roots.io/guides/deploying-to-kinsta-with-trellis/](https://roots.io/guides/deploying-to-kinsta-with-trellis/)

Het openen van de live omgeving op SSH kan handig zijn om snel te controleren of alles er op staat en evt. Met WP_CLI te werken.