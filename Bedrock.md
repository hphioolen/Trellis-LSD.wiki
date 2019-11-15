Volg bedrock installatie. 

`$ composer create-project roots/bedrock`

Let op de manier van installeren van plugins. Dit is erg makkelijk als we gaan werken met Deployment naar live server. Het zorgt namelijk voor het automatisch installeren van de plugins op je live / staging / local omgeving. 

In bedrock staat je config bestand(en). Die is hiernaartoe verschoven en staat in de map "config". Het is niet langer 1 bestand, maar een serie waarbij de local en staging omgeving met wijzigingen worden overschreven. Voor Multisite omgevingen moeten hier ook wat wijzigingen doorgevoerd worden.  

### Ervaring:
Je kunt een bestaande composer overnemen (als hij niet te oud is) dat kan handig zijn, omdat je dan niet alle onderdelen zelf hoeft te installeren met “Composer install”. Als de vorige niet al te oud is, moet dit goed werken. Let wel op dat een aantal installaties, “secret keys” nodig hebben die je wel mee moet kopieren.

Local development staat nu op een bedrock installatie. 