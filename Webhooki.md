Webhooki to dodatkowa funkcja wtyczki. Pozwala skonfigurować powiadomienia Discord lub między praktycznie dowolnymi mikroserwisami. System obsługuje zapytania typu GET oraz POST ze zmiennymi działającymi zarówno w linku jak i w ciele zapytania.

### Struktura konfiguracji
```yaml
webhooks:
- url: 'xyz'
  method: 'POST' # POST lub GET (opcjonalne), domyslnie GET
  content: '' # cialo zapytania (wysylane tylko przy method POST)
- url: 'xyz'
  method: 'POST'
- url: 'xyz'
```

### Dostępne zmienne (zgodnie z dokumentacją json api) [format: {nazwa}, np. {nick}, {general.ip}]
- nick
- general.ip
- general.asn
- general.provider
- general.country
- risks.total
- risks.proxy
- risks.country
- risks.asn
- risks.provider
- score.noproxy
- score.abuseipdb
- suggestions.verify
- suggestions.block

### Przykłady

#### Przykład (GET)
```yaml
- url: https://example.com/testhook
```

#### Przykład (GET ze zmiennymi)
```yaml
- url: https://example.com/testhook?nick={nick}&ip={general.ip}&verify={suggestions.verify}&block={suggestions.block}
```

#### Przykład (POST)
```yaml
- url: https://example.com/testhook
  method: POST
```

#### Przykład (POST z body json)
```yaml
- url: 'https://example.com/testhook'
  method: POST
  content: |-
    {
    "nick": "{nick}",
    "ip": "{general.ip}",
    "verify": "{suggestions.verify}",
    "block": "{suggestions.block}"
    }
```

#### Przykład (POST z body json) [Discord, wystarczy zmienić url]
```yaml
- url: 'https://discord.com/api/webhooks/xxx/yyy'
  method: POST
  content: |-
     {
      "embeds": [{
        "title": "Informacja",
        "description": "Sprawdzono IP gracza",
        "url": "https://www.okaeri.eu/services/noproxy",
        "color": 2067691,
        "footer": {
          "icon_url": "https://www.okaeri.eu/static/img/favicon.png",
          "text": "okaeri.eu"
        },
        "author": {
          "name": "OK! No.Proxy",
          "url": "https://www.okaeri.eu/services/noproxy",
          "icon_url": "https://www.okaeri.eu/static/img/aicensor.jpg"
        },
        "fields": [
          {
            "name": "Nick",
            "value": "{nick}",
            "inline": true
          },
          {
            "name": "IP",
            "value": "{general.ip}",
            "inline": true
          },
          {
            "name": "Kraj",
            "value": "{general.country}",
            "inline": true
          },
          {
            "name": "Dostawca",
            "value": "{general.provider}",
            "inline": true
          },
          {
            "name": "ASN",
            "value": "{general.asn}",
            "inline": true
          },
          {
            "name": "Risks",
            "value": "{risks.total}",
            "inline": true
          },
          {
            "name": "Proxy",
            "value": "{risks.proxy}",
            "inline": true
          },
          {
            "name": "Block",
            "value": "{suggestions.block}",
            "inline": true
          },
          {
            "name": "Verify",
            "value": "{suggestions.verify}",
            "inline": true
          }
        ]
      }]
     }
```