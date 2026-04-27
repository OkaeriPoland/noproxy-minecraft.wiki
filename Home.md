Po instalacji wtyczki w folderze ``./plugins/NoProxy/`` wygeneruje się plik ``config.yml``. Należy ustawić wartości zgodnie z poniższymi instrukcjami:
 
```yaml
# Klucz prywatny API
token: "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"

# Wiadomosci
message-prefix: "&f&lNo.Proxy&7: "
message-player-info: |-
  {PREFIX}&cKorzystanie z serwerow VPN lub proxy jest zabronione na tym serwerze.
  &cJesli uwazasz to za blad skontaktuj sie z administracja.
  &f
  &cPomoc: &ehttps://example.com/forum

# Biala lista (wpisane nicki lub ip nie beda blokowane)
white-list:
  - 127.0.0.1

# Webhooki (wiecej w zakladce webhooki)
webhooks: []
```