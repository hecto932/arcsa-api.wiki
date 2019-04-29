# Users

Esta entidad maneja los datos de un usuario común en un sistema.

## GET /api/users

Usando este método puedes traerte todos los usuarios registrados en el sistema.

```javascript
{
    "error": false,
    "pageNumber": null,
    "numberEntries": 0,
    "data": []
}
```

## POST /api/users

Usando este métodos podrás dar de alta usuarios usando la API

```javascript
{
    "name": "Hector Flores",
    "age": 27,
    "username": "hecto932",
    "avatar": "https://avatars3.githubusercontent.com/u/5354758?s=460&v=4",
    "email": "hector@me.com",
    "password": "2016250412",
    "role": "admin"
}
```

## PUT /api/users/:user_id

Con este metodo podras actualizar un usuario en la base de datos usando su user_id

```javascript
{
    "name": "Hector Flores",
    "age": 27,
    "username": "hecto932",
    "avatar": "https://avatars3.githubusercontent.com/u/5354758?s=460&v=4",
    "password": "2016250412",
    "role": "admin"
}
```

## DELETE /api/users/:user_id

Usando este metodo podras eliminar un usuario de la base de datos, si existe.
