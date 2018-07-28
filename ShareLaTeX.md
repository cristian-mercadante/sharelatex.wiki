## Introduzione
Dopo aver eseguito `sudo docker-compose up -d`, tre container si saranno avviari usando le impostazioni in [`docker-compose.yml`](https://github.com/cristian-mercadante/sharelatex/blob/master/docker-compose.yml). Ovviamente questi container saranno `mongo`,`redis` e `sharelatex`. Le impostazioni sono passate a ShareLaTeX usando variabili di ambiente.

## Setup
`SHARELATEX_APP_NAME` è il nome dell'applicazione, che verrà mostrato nella barra di navigazione del browser.

`SHARELATEX_SITE_URL` è l'URL dell'installazione locale.

`SHARELATEX_NAV_TITLE` è il nome dell'applicazione, che verrà mostrato in alto a sinistra.

`SHARELATEX_HEADER_IMAGE` è l'URL di un immagine, che verrà mostrata in alto a sinistra al posto di `SHARELATEX_NAV_TITLE` (se impostata).

`SHARELATEX_ADMIN_EMAIL` è l'email dell'amministratore, che verrà mostrata in fase di registrazione di un utente.

`SHARELATEX_LEFT_FOOTER` è un array JSON in cui si può aggiungere testo HTML che verrà mostrato in basso a sinistra.

`SHARELATEX_RIGHT_FOOTER` è un array JSON in cui si può aggiungere testo HTML che verrà mostrato in basso a destra.

### Lingua
`SHARELATEX_SITE_LANGUAGE` può essere impostata con:
* `en` = inglese (default)
* `es` = spagnolo
* `pt` = portoghese
* `de` = tedesco
* `fr` = francese
* `cs` = ceco
* `nl` = olandese
* `sv` = svedese
* `it` = italiano
* `tr` = turco
* `cn` = cinese (semplificato)
* `no` = norvegiese
* `da` = danese
* `ru` = russo
* `ko` = coreano
* `ja` = giapponese

### Multi-lingua (_non funziona correttamente_)
`SHARELATEX_LANG_DOMAIN_MAPPING` può essere impostata per utilizzare più lingue per container. Utilizzare una stringa JSON, ad esempio:
```yml
SHARELATEX_LANG_DOMAIN_MAPPING: '
    {
      "www": {
        "lngCode": "en",
        "url": "http:\/\/www.mysite.com"
      },
      "fr": {
        "lngCode": "fr",
        "url": "http:\/\/fr.mysite.com"
      },
      "de": {
        "lngCode": "de",
        "url": "http:\/\/de.mysite.com"
      },
      "sv": {
        "lngCode": "sv",
        "url": "http:\/\/sv.mysite.com"
      },
      "zh": {
        "lngCode": "zh-CN",
        "url": "http:\/\/zh.mysite.com"
      },
      "es": {
        "lngCode": "es",
        "url": "http:\/\/es.mysite.com"
      }
    }'
```