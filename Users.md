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

Algunas reglas:

* Los roles pueden ser solo: ['admin', 'normal']
* Las contraseñas deben contener mínimo 10 caracteres.

**request body**

```javascript
{
    "name": "Hector Flores",
    "age": 27,
    "username": "hector.arcsa",
    "avatar": "https://avatars3.githubusercontent.com/u/5354758?s=460&v=4",
    "email": "hector.flores@arcsa.com.mx",
    "password": "1234567890",
    "role": "normal"
}
```

**response**

```javascript
{
    "error": false,
    "pageNumber": null,
    "numberEntries": 1,
    "data": [
        {
            "_id": "5cc71bcb0c2ac948d987b9a5",
            "name": "Hector Flores",
            "age": 27,
            "username": "hector.arcsa",
            "avatar": "https://avatars3.githubusercontent.com/u/5354758?s=460&v=4",
            "email": "hector.flores@arcsa.com.mx"
        }
    ]
}
```

## PUT /api/users/:user_id

Con este metodo podras actualizar un usuario en la base de datos usando su user_id

Algunas reglas: 
* Para actualizar, puedes cambiar todo, a excepcion del username.

* NECESITAS TOKEN DE AUTORIZACIÓN

**request body**
```javascript
{
    "name": "Hector Flores 22",
    "age": 27,
    "avatar": "https://avatars3.githubusercontent.com/u/5354758?s=460&v=4",
    "password": "2016250412"
}
```

**response**

```javascript
{
    "error": false,
    "pageNumber": null,
    "data": {
        "_id": "5cc7200a813f9653b2aabe4a",
        "name": "Hector Flores 22",
        "age": 27,
        "username": "hecto932",
        "avatar": "https://avatars3.githubusercontent.com/u/5354758?s=460&v=4",
        "email": "hecto@arcsa.com.mx",
        "role": "admin"
    }
}
```

## DELETE /api/users/:user_id

Usando este metodo podras eliminar un usuario de la base de datos, si existe.

* NECESITAS TOKEN DE AUTORIZACIÓN

**response**

```javascript
{
    "error": false,
    "pageNumber": null,
    "numberEntries": 1,
    "data": [
        {
            "_id": "5cc7200a813f9653b2aabe4a"
        }
    ]
}
```
