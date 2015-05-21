**Testes realizados no Ubuntu 15.04**

**Versão curl:** curl 7.38.0 (x86_64-pc-linux-gnu)

***


## Serviço helloworld_service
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