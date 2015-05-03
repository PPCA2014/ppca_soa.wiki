## Teste 01
Objetivo: Enviar um JSON grande ao servidor através de uma requisição POST.

curl:
```
curl -vX POST localhost:2301/hellow_world/2015?demo=1 -d @dados.json
```

Conteúdo do arquivo dados.json:
```
{"employees":[
    {"firstName":"John", "lastName":"Doe"},
    {"firstName":"Anna", "lastName":"Smith"},
    {"firstName":"Peter", "lastName":"Jones"},
    {"firstName":"John", "lastName":"Doe"},
    {"firstName":"Anna", "lastName":"Smith"},
    {"firstName":"Peter", "lastName":"Jones"},
    {"firstName":"John", "lastName":"Doe"},
    {"firstName":"Anna", "lastName":"Smith"},
    {"firstName":"Peter", "lastName":"Jones"},
    {"firstName":"John", "lastName":"Doe"},
    {"firstName":"Anna", "lastName":"Smith"},
    {"firstName":"Peter", "lastName":"Jones"},
    {"firstName":"John", "lastName":"Doe"},
    {"firstName":"Anna", "lastName":"Smith"},
    {"firstName":"Peter", "lastName":"Jones"},
    {"firstName":"John", "lastName":"Doe"},
    {"firstName":"Anna", "lastName":"Smith"},
    {"firstName":"Peter", "lastName":"Jones"},
    {"firstName":"John", "lastName":"Doe"},
    {"firstName":"Anna", "lastName":"Smith"},
    {"firstName":"Peter", "lastName":"Jones"},
    {"firstName":"John", "lastName":"Doe"},
    {"firstName":"Anna", "lastName":"Smith"},
    {"firstName":"Peter", "lastName":"Jones"},
    {"firstName":"John", "lastName":"Doe"},
    {"firstName":"Anna", "lastName":"Smith"},
    {"firstName":"Peter", "lastName":"Jones"},
    {"firstName":"John", "lastName":"Doe"},
    {"firstName":"Anna", "lastName":"Smith"},
    {"firstName":"Peter", "lastName":"Jones"},
    {"firstName":"Celson", "lastName":"Doe"},
    {"firstName":"Rodrigo", "lastName":"Smith"},
    {"firstName":"Marcio", "lastName":"Jones"},
    {"firstName":"Maria", "lastName":"Doe"},
    {"firstName":"Joao", "lastName":"Smith"},
    {"firstName":"Everton", "lastName":"Agilar"}
]}
```

Servidor:
```
POST /hellow_world/2015
Header:
        Expect:  "100-continue"
        HTTP-Version:  "HTTP/1.1"
        Url:  "/hellow_world/2015"
        Accept:  "*/*"
        Metodo:  "POST"
        Content-Type:  "application/x-www-form-urlencoded"
        Content-Length:  1633
        Query:  [{"demo","1"}]
        User-Agent:  "curl/7.38.0"
Payload: {"employees":[{"firstName":"John","lastName":"Doe"},{"firstName":"Anna","lastName":"Smith"},{"firstName":"Peter","lastName":"Jones"},{"firstName":"John","lastName":"Doe"},{"firstName":"Anna","lastName":"Smith"},{"firstName":"Peter","lastName":"Jones"},{"firstName":"John","lastName":"Doe"},{"firstName":"Anna","lastName":"Smith"},{"firstName":"Peter","lastName":"Jones"},{"firstName":"John","lastName":"Doe"},{"firstName":"Anna","lastName":"Smith"},{"firstName":"Peter","lastName":"Jones"},{"firstName":"John","lastName":"Doe"},{"firstName":"Anna","lastName":"Smith"},{"firstName":"Peter","lastName":"Jones"},{"firstName":"John","lastName":"Doe"},{"firstName":"Anna","lastName":"Smith"},{"firstName":"Peter","lastName":"Jones"},{"firstName":"John","lastName":"Doe"},{"firstName":"Anna","lastName":"Smith"},{"firstName":"Peter","lastName":"Jones"},{"firstName":"John","lastName":"Doe"},{"firstName":"Anna","lastName":"Smith"},{"firstName":"Peter","lastName":"Jones"},{"firstName":"John","lastName":"Doe"},{"firstName":"Anna","lastName":"Smith"},{"firstName":"Peter","lastName":"Jones"},{"firstName":"John","lastName":"Doe"},{"firstName":"Anna","lastName":"Smith"},{"firstName":"Peter","lastName":"Jones"},{"firstName":"Celson","lastName":"Doe"},{"firstName":"Rodrigo","lastName":"Smith"},{"firstName":"Marcio","lastName":"Jones"},{"firstName":"Maria","lastName":"Doe"},{"firstName":"Joao","lastName":"Smith"},{"firstName":"Everton","lastName":"Agilar"}]}
```

## Teste 02
Objetivo: Enviar um JSON pequeno ao servidor através de uma requisição POST.

curl:
```
curl -vX POST localhost:2301/aluno/listagem_formandos -d"{\"data_inicial\":\"01/01/2015\",\"data_final\":\"30/06/2015\"}"
```

Servidor:
```
POST /aluno/listagem_formandos
Header:
        HTTP-Version:  "HTTP/1.1"
        Url:  "/aluno/listagem_formandos"
        Accept:  "*/*"
        Metodo:  "POST"
        Content-Type:  "application/x-www-form-urlencoded"
        Content-Length:  55
        Query:  []
        User-Agent:  "curl/7.38.0"
Payload: {"data_inicial":"01/01/2015","data_final":"30/06/2015"}
```

## Teste 03
Objetivo: Testar um requisição GET simples sem querystring.

curl:
```
curl -vX GET localhost:2301/aluno/100
```

Servidor:
```
GET /aluno/100
Header:
        HTTP-Version:  "HTTP/1.1"
        Url:  "/aluno/100"
        Accept:  "*/*"
        Metodo:  "GET"
        Query:  []
        User-Agent:  "curl/7.38.0"
Payload: []
```

## Teste 04 
Objetivo: Testar a leitura de vários parâmetros querystring de uma requisição GET.

curl:
```
curl -vX GET "localhost:2301/aluno/?fields=nome,cpf&ano_ingresso=2015&sort=nome&analitoco=1"
```

Servidor:
```
GET /aluno/
Header:
        HTTP-Version:  "HTTP/1.1"
        Url:  "/aluno/"
        Accept:  "*/*"
        Metodo:  "GET"
        Query:  [{"fields","nome,cpf"},
                 {"ano_ingresso","2015"},
                 {"sort","nome"},
                 {"analitoco","1"}]
        User-Agent:  "curl/7.38.0"
Payload: []
```



