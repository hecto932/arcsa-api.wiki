# Token

Usando los siguientes métodos podrás solicitar un token de autorización.

## POST /api/token

Para realizar tareas de modificacion y eliminacion necesitarás las siguientes credenciales para autenticación via basic.

```javascript
username: admin
password: <password>
```

**response**
```javascript
{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJhZG1pbiIsImVtYWlsIjoiYWRtaW5AYWRtaW4uY29tIiwiaWF0IjoxNTU2NTUzMjQxLCJleHAiOjE1NTY1ODIwNDF9.qvyKqHMd9JWGCct5ChCTw1TtV8kpMaSrVrSRrR-ddgw"
}
```

Este token deberás enviarlo como Bearer <token> en el header de tus peticiones.