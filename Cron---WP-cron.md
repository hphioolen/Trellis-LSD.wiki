Trellis stelt met ansible automatisch de wp-cron op een crontab die gedraaid moet worden op de server. Het lijkt er nu nog op dat de instellingen niet goed staan op de server van Kinsta. Mogelijk is dat een instelling in trellis die kan worden aangepast. 

Nu lijkt het er op dat de crontab aangepast moet worden naar: https://localhost/web/wp/

log in ssh op de server
crontab -e uitvoeren


### nog controleren:
na een update (ansible playbook) verandert de crontab dan weer terug naar de ansble instelling?