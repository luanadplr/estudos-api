# Desenvolvimento de API (Application Programming Interface)

API é um tipo de aplicação back-end padronizada para servir dados a outras aplicações.

`# Se você não sabe explicar algo sem ser mostrando o que você sabe fazer codando, você não sabe o que é aquilo`

## Sentido Semântico

1. Application Programming (Programação de aplicativos)

Escrever linhas de código que solucionam problemas de negócio

2. Interface

No mundo da programação, é um contrato. Regras e padrões que todos os lados tem que seguir

3. Application Programming Interface (API)

Programação de aplicativos orientada a contratos; Aplicação programada para servir dados a um negócio seguindo um padrão de contrato/protocolo

- Ex. de contratos: Protocolo HTTP, HTTP/3, HTTPS, WebSocket (Chats, aplicações em tempo real), TCP (Email), UDP, SMPTP, FTP (Arquivos)

## Para que serve?

Receber e processar dados em serviços e responder outras aplicações (sejam backend ou frontend)

## Características de uma aplicação

1. Ter um protocolo de comunicação rígido tanto para responder (response) coisas quanto para requisitar (request) coisas

```
Protocolo HTTP
# Sempre serve algum conteúdo (content) seguindo os padrões do protocolo
# Pode retornar um texto, json, bloco de HTML, XML
# Padrões de arquitetura: REST
```

## REST (Representational State Transfer)

Também pode ser considerado um exemplo de contrato, pois são padrões e regras a serem seguidas

1. Representational State (Estado Representacional)

É a representação de um conteúdo que tem dentro de algum lugar, seja uma variável, objetos, arquivos e etc. `# var user = luanadplr`

2. Transfer

Transferência de informações

3. API REST

Uma aplicação baseada em contratos que consegue pegar algum conteúdo que está dentro dela e transferir para outro lugar/aplicação/front-end

### RESTful

- Arquitetura Cliente x Servidor (Front-end e Back-end separados)
- Comunicação stateless (Comunicação sem estado, o back-end transfere dados sem armazenar nenhum dado, ela acontece e morre)
- Cache (Pegar requests iguais e armazenar em cache, não precisando fazer a requisição novamente)
- Interface uniforme (Retorna sempre o mesmo formato do conteúdo, o tipo de dado que devolve é sempre o mesmo)
- Sistema em camadas (Respeita as pastas e subpastas da aplicação)

`# Se você tem o back-end e o front-end dentro do mesmo projeto, você tem um monolíto, não um projeto REST.`
