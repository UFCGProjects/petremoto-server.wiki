# Usuário

1. Criar usuário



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
