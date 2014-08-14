# Usuário

1. [Criar usuário](#criar-usuário)
2. [Editar um usuário](#editar-um-usuário  )  
3. [Recuperar as informações de um usuário](#recuperar-as-informações-de-um-usuário)  
4. [Login no sistema](#login-no-sistema)  
5. [Adicionar um dispenser](#adicionar-um-dispenser)
6. [Verificar se o dispenser deve alimentar](#verificar-se-o-dispenser-deve-alimentar)
7. [Setar o dispenser para alimentar](#setar-o-dispenser-para-alimentar)
8. [Setar o status do dispenser](#setar-status-do-dispenser)


### Criar usuário

> `POST http://petremoto.herokuapp.com/api/user/`  

**Input**

Nome | Tipo | Descrição
:---: | :---: | ---
`username` | `string` | **Required**. Username do novo usuário.
`password` | `string` | **Required**. Password do novo usuário.
`firstname` | `string` | **Required**. Primeiro nome do usuário.
`lastname` | `string` | **Required**. Sobrenome do usuário.
`email` | `string` | **Required**. Email do usuário.  


**Exemplo**

```json
{
  "username": "superpet",
  "password": "mysecretpass",
  "firstname": "Super",
  "lastname": "Pet",
  "email": "pet@shop.com"
}
```

**Resposta**

```json
{
    "status": "success",
    "msg": "user created"
}
```  


### Editar um usuário  

> `POST http://petremoto.herokuapp.com/api/user/edit`

**Input**

Nome | Tipo | Descrição
:---: | :---: | ---
`id` | `string` | **Required**. Id do usuário.
`password` | `string` | Novo password do usuário.
`firstname` | `string` | Novo nome do usuário.
`lastname` | `string` | Novo sobrenome do usuário.
`email` | `string` | Novo email do usuário.

**Exemplo**

```json
{
  "id": "53e5b1d747f4150200000001",
  "password": "idontwannathatpass",
  "firstname": "Awesome"
}
```

**Resposta**  

```json
{
    "status": "success",
    "msg": "user edited"
}
```  
  

### Recuperar as informações de um usuário  

> `GET http://petremoto.herokuapp.com/api/user`

**Parêmetros**

Nome | Tipo | Descrição
:---: | :---: | ---
`id` | `string` | **Required**. Id do usuário.

**Exemplo**  

> `http://petremoto.herokuapp.com/api/user?id=53e5b1d747f4150200000001`  

**Resposta**  

```json
{
    "users": {
        "__v": 0,
        "_id": "53e5b1d747f4150200000001",
        "email": "matheus@gmail.com",
        "firstname": "matheus",
        "lastname": "sampaio",
        "password": "a",
        "username": "matheus",
        "dispensers": [
            {
                "name": "DispenserQuerida",
                "serial": "ABCD",
                "_id": "53e5b20847f4150200000002",
                "__v": 0,
                "last_time_check": "2014-08-09T05:30:48.693Z",
                "last_time_fed": "2014-08-09T05:30:48.692Z",
                "feed": false,
                "status": "OFFLINE"
            }
        ]
    }
}
```

### Login no sistema  

> `GET http://petremoto.herokuapp.com/api/user/login`  

**Parêmetros**

Nome | Tipo | Descrição
:---: | :---: | ---
`username` | `string` | **Required**. Username do usuário.
`password` | `string` | **Required**. Password do usuário.

**Exemplo**

> `http://petremoto.herokuapp.com/api/user/login?username=matheus&password=idontwannathatpass`

**Resposta**

```json
{
    "users": [
        {
            "__v": 0,
            "_id": "53e5b1d747f4150200000001",
            "email": "matheus@gmail.com",
            "firstname": "awesome",
            "lastname": "sampaio",
            "password": "idontwannathatpass",
            "username": "matheus",
            "dispensers": [
                "53e5b20847f4150200000002"
            ]
        }
    ]
}
```


## Dispenser

### Adicionar um dispenser

> `POST http://petremoto.herokuapp.com/api/user/dispenser`  

**Input**

Nome | Tipo | Descrição
:---: | :---: | ---
`id` | `string` | **Required**. Id do usuário.
`serial` | `string` | **Required**. Serial do dispenser.
`name` | `string` | **Required**. Nome do dispenser.


**Exemplo**

```json
{
  "id": "53e5b1d747f4150200000001",
  "serial": "ABCDEF",
  "name": "DispenserQuerida"
}
```

**Resposta**

```json
{
    "status": "success",
    "user": {
        "__v": 0,
        "_id": "53e5b1d747f4150200000001",
        "email": "matheus@gmail.com",
        "firstname": "awesome",
        "lastname": "sampaio",
        "password": "idontwannathatpass",
        "username": "matheus",
        "dispensers": [
            "53e5b20847f4150200000002",
            "53e5ba8f47f4150200000009"
        ]
    }
}
```  


### Verificar se o dispenser deve alimentar

> `GET http://petremoto.herokuapp.com/api/user/dispenser/check`  

**Parêmetros**

Nome | Tipo | Descrição
:---: | :---: | ---
`serial` | `string` | **Required**. Serial do dispenser.
`refresh` | `boolean` | Se deve atualizar a ultima hora do check.

**Exemplo**

```json
{
  "serial": "ABCDEF",
  "refresh": true
}
```

**Resposta**

```json
{
    "status": "success", 
    "feed": false
}
```  

### Setar o dispenser para alimentar

> `POST http://petremoto.herokuapp.com/api/user/dispenser/feed`  

**Input**

Nome | Tipo | Descrição
:---: | :---: | ---
`serial` | `string` | **Required**. Serial do dispenser.
`feed` | `boolean` | **Required**. Boolean se o dispenser deve alimentar.

**Exemplo**

```json
{
  "serial": "ABCDEF",
  "feed": true
}
```

**Resposta**

```json
{
    "status": "success", 
    "msg": "1 dispenser updated"
}
```  


### Setar status do dispenser

> `POST http://petremoto.herokuapp.com/api/user/dispenser/status`  

**Input**

Nome | Tipo | Descrição
:---: | :---: | ---
`serial` | `string` | **Required**. Serial do dispenser.
`staus` | `enum` | **Required**. Novo status do dispenser. Um desses: `EMPTY`, `ALMOST_EMPTY`, `BLOCKED`, `OFFLINE`, `NORMAL`.

**Exemplo**

```json
{
  "serial": "ABCDEF",
  "status": "NORMAL"
}
```

**Resposta**

```json
{
    "status": "success",
    "msg": "status setted"
}
```  
