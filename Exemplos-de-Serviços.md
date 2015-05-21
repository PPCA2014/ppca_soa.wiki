### Observações Importantes
* Versão curl:** curl 7.38.0 (x86_64-pc-linux-gnu)
* Servidor aceita somente payload no formato JSON
* Responses são gerados somente no formato JSON


### Serviço helloworld_service

***

**URL:** /hello_world

**Objetivo:** retornar "Ola mundo!!!"

**Método:** GET

curl:
```
curl -X GET localhost:2301/hello_world
{"message": "Ola mundo!!!"}
```

Servidor:
```
GET /hello_world
Header:
        HTTP-Version:  "HTTP/1.1"
        Url:  "/hello_world"
        Accept:  "*/*"
        Metodo:  "GET"
        Query:  []
        User-Agent:  "curl/7.38.0"
looking for service.
 URL. [{"/hello_world","helloworld_service:execute"}]
```

### Serviço info_service

***

**URL 1:** / 

**URL 2:** /info 

**Objetivo:** retornar "Its Works!"

**Método:** GET

curl:
```
curl -X GET localhost:2301/
{"message": "It works!!!"}
```

Servidor:
```
GET /hello_world
Header:
        HTTP-Version:  "HTTP/1.1"
        Url:  "/hello_world"
        Accept:  "*/*"
        Metodo:  "GET"
        Query:  []
        User-Agent:  "curl/7.38.0"
looking for service.
 URL. [{"/hello_world","helloworld_service:execute"}]
```