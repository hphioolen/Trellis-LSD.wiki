Het toevoegen van Plugins die niet op de Wordpress packagist staan, gaat bijna in alle gevallen even anders. 

Voor Gravity Forms voegen we de Gravityform Package toe in de "repositories":
https://packagist.org/packages/gotoandplay/gravityforms-composer-installer

De Gravityhelp website is alleen niet meer actief. Hiervoor heb ik dus de downloadlink gebruikt die in de admin staat van Gravityforms. (een amazon link)

`"4": {
      "type": "package",
      "package": {
        "name": "gravityforms/gravityforms",
        "version": "2.4.6.15",
        "type": "wordpress-plugin",
        "dist": {
          "type": "zip",
          "url": "http://www.gravityhelp.com/wp-content/plugins/gravitymanager/api.php?op=get_plugin&slug=gravityforms&key={%WP_PLUGIN_GF_KEY}"
        },
        "require": {
          "composer/installers": "^1.4",
          "gotoandplay/gravityforms-composer-installer": "^1.0"
        }
      }
    }`

In de package staat dat er een GF KEY moet worden meegestuurd met de link. 
Die zetten we net als bij ACF in de vault.

Deze key kan je vinden in je GF account.

elke keer dat er een update is van GF, moet er een nieuwe AWS link ingezet worden. 
Die kopieer je vanaf je GF account. Wat kan is gelijk met de composer update van je lokale systeem, gelijk de servers updaten. 

Wat fout gaat is: lokaal je update draaien, lang wachten (zodat de AWS link is verlopen) en vervolgens de staging en live proberen te updaten. Lokaal werkt het dan, maar remote zal hij een fout melden. 


