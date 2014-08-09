# Usuário

1. Criar usuário



### Criar usuário

> POST http://petremoto.herokuapp.com/api/user/

**Input**

Nome | Tipo | Descrição
:---: | :---: | :---:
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
