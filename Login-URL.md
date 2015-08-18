La URL es generada siguiendo una serie de parámetros que cuenta con el [**token de seguirad**](Token-de-Seguridad) y el punto de retorno  al que se dirige tras iniciar sesión.

- Syntax: [URL AJENJO]/login/r?s=[TOKEN SESSION]&r=[URL RETURN]

| Parámetro | Descripción |
| ---- | ---- |
| URL AJENJO | Url del servidor ajenjo. |
| TOKEN SESSION | Este es el token asociado a la sesión que la aplicación maneja del usuario. |
| URL RETURN | Identifica la url a la que retorna el usuario tras haber iniciado sesión |

- Ex: `https://session.example.com/login/r?s=1111111111&r=https://app.example.com/hello`

