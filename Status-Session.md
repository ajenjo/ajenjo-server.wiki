URL: `/api/status`

EX: https://session.example.com/api/status

Muestra el actual estado la sesión actual. Con la que el usuario tiene acceso al servicio.

Este retorna el estado de la sesión según el usuario, la cual retornara los siguientes parámetros.

| Name | Definición |
| ---- | ---- |
| login | Indica si la sesión se encuentra iniciada o no. Mostrando `false` como no iniciada y `true` como iniciada. |
