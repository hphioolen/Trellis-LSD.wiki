## Deployment instellingen
Om nu te kunnen publiceren naar een Kinsta webomgeving, moeten er instellingen worden veranderd in de “trellis” omgeving. Je kan hierdoor een aantal zaken automatiseren en zorgen dat alles correct werkt op de Kinsta server.

Installeren op kinsta volgens de instructie op [https://kinsta.com/blog/bedrock-trellis/](https://kinsta.com/blog/bedrock-trellis/)

Je kunt het beste de staging en live omgeving tegelijk aanmaken. Let wel goed op dat je de juiste omgeving kiest.

Er zijn echter nog een paar zaken die anders moeten dan in de instructie, die staan hier als laatste in opgenomen.

**Let op: **
Elk bestand in deze instellingen mappen moeten met het juiste domein zijn uitgerust. Om matches te maken moeten die hetzelfde zijn. Je maakt zeg maar instellingen binnen het domein. Omdat alles staat ingevuld als “example.com" gaat dit snel mis…

De volgende bestanden moeten worden aangepast voor Kinsta:

* Ansible.cfg
* Group_vars/staging/main.yml
* Group_vars/staging/vault.yml
* Group_vars/staging/wordpress_sites.yml
* Group_vars/production/main.yml
* Group_vars/ production /vault.yml
* Group_vars/ production /wordpress_sites.yml
* Roles/Deploy/hooks/finalize-after.yml
* Deploy-hooks/build-before.yml
* Hosts/staging
* Hosts/production

**Build before**  
In de Kinsta omgeving hebben we geen Yarn draaien. Hierom is het dus zo dat we de “Dist” en “vendor” folders dus moeten maken op de lokale machine en die moeten pushen naar de live server. Gelukkig kan dat automatisch. Het bestand “build-before.yml” zorgt daarvoor. 
Het is bijna correct ingevuld, je moet alleen de “comments” uitzetten. 
**EN: vervang Sage voor je thema naam!**

**De Finalize-after**  
Regelt het gebruiken van “composer” op de server. Die wordt dan automatisch afgevuurd. Daarnaast is er ook een instelling om de kinsta caching te herladen. De onderste regel (PHP reload) moet juist weer worden verwijdert. De instellingen op de site van Kinsta, lijken niet goed te staan. 