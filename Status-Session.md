URL: `/api/status`

EX: https://session.example.com/api/status

Muestra el actual estado la sesión actual. Con la que el usuario tiene acceso al servicio.

Este retorna el estado de la sesión según el usuario, la cual retornara los siguientes parámetros.

````json
{
  "login": false
}
```
| Nombre | Definición |
| ---- | ---- |
| login | Indica si la sesión se encuentra iniciada o no. Mostrando `false` como no iniciada y `true` como iniciada. |

Una ves que el usuario aya iniciado, esta se muestran los siguientes parámetros.

```json
{
  "login": true,
  "momory": {
    "sesionactive": true
  },
  "user": {
    "groups": [],
    "permissions": [],
    "user": "abc",
    "email": "abc@abc.com",
    "status": false,
    "createdAt": "2015-08-18T05:40:43.110Z",
    "updatedAt": "2015-08-18T05:46:46.156Z",
    "id": 1
  }
}
```
| Nombre | Definición |
| ---- | ---- |
| momory | Esta es un memoria que se almacena junto a la sesión. |
| user | Indentifica la credencial del usuario |
| user.groups | Contiene un arreglo de todos los grupos al cual el usuario pertenece |
| user.permissions | Contiene un arreglo con todos los permisos que posee el usuario, los cuales están asociados a los grupos. |
| user.user | Contiene el nombre del usuario. |
| user.email | Contiene el Email asociado al usuario. |
| user.status | Este parámetro identifica si el usuario a validado su cuenta de email. |