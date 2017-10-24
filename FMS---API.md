FMS'S REST API is currently made of 3 resources
* POST feedback - creates feedback with message## ## ## ## ## ##  for given user
```json
{
  "message": "Get schwifty !",
  "authorUsername": "postman"
}
```
* GET seznam vsech odeslanych zpetnych vazeb (obsahuji navic systemem doplnene id a datum s casem vlozeni) - hotovo
* GET s parametrem obsahujici jmeno pro vyfiltrovani vraceneho seznamu podle daneho jmena odesilatele