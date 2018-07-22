## Introduction
After the execution of `sudo docker-compose up -d`, three containers will start up using [`docker-compose.yml`](https://github.com/cristian-mercadante/sharelatex/blob/master/docker-compose.yml) settings. Of course these containers are `mongo`,`redis` and `sharelatex`. Settings are passed to ShareLaTeX by environment variables.

## Setup
`SHARELATEX_APP_NAME` is the name of the application, that will be displayed on the navigation bar in the browser.

`SHARELATEX_SITE_URL` ???

`SHARELATEX_NAV_TITLE` is the name of the application, that will be displayed top left.

`SHARELATEX_HEADER_IMAGE` is the URL of an image that will be displayed top left. If set, it will overlap the title in `SHARELATEX_NAV_TITLE`.

`SHARELATEX_ADMIN_EMAIL` is the email of the administrator. It will be displayed when a new user is registering.

`SHARELATEX_LEFT_FOOTER` is a JSON array in which you can add HTML text that will be displayed bottom left.

`SHARELATEX_RIGHT_FOOTER` is a JSON array in which you can add HTML text that will be displayed bottom right.

`SHARELATEX_EMAIL_FROM_ADDRESS` ???

`SHARELATEX_EMAIL_AwS_SES_ACCESS_KEY_ID` ???

`SHARELATEX_EMAIL_AwS_SES_SECRET_KEY` ???

`SHARELATEX_EMAIL_SMTP_HOST` ???

`SHARELATEX_EMAIL_SMTP_PORT` ???

`SHARELATEX_EMAIL_SMTP_SECURE` ???

`SHARELATEX_EMAIL_SMTP_USER` ???

`SHARELATEX_EMAIL_SMTP_PASS` ???

`SHARELATEX_EMAIL_SMTP_TLS_REJECT_UNAUTH` ???

`SHARELATEX_EMAIL_SMTP_INGORE_TLS` ???

`SHARELATEX_CUSTOM_EMAIL_FOOTER` ???

### Language
`SHARELATEX_SITE_LANGUAGE` can be set with:
* `en` = english (default)
* `es` = spanish
* `pt` = portuguese
* `de` = german
* `fr` = french
* `cs` = czech
* `nl` = dutch
* `sv` = swedish
* `it` = italian
* `tr` = turkish
* `cn` = chinese (simplified)
* `no` = norwegian
* `da` = danish
* `ru` = russian
* `ko` = korean
* `ja` = japanese

### Multilanguage
`SHARELATEX_LANG_DOMAIN_MAPPING` can be used to set multiple languages per container. Use a JSON string, for example:
```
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
        "url": "http:\/\/es.mysite.com",
      }
    }'
```