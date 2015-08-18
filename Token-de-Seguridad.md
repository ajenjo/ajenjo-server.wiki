Ajenjo usa un token que asocia a cada sesión del usuario. para la que es usado para unir cada aplicación en la sesión principal de ajenjo.

Esta es recuperada de la respuesta del servidor de ajenjo. al momento de capturar el estado de la [sesión](./Status-Session) la que se encuentra dentro de la cookie(`set-cookie`) generada por el servidor de ajenjo (`ajenjo.session`).

Ex: `GET /api/status`

```http
HTTP/1.1 200 OK
X-Powered-By: Sails <sailsjs.org>
Access-Control-Allow-Origin: 
Access-Control-Allow-Credentials: 
Access-Control-Allow-Methods: 
Access-Control-Allow-Headers: 
Content-Type: application/json; charset=utf-8
Content-Length: 15
ETag: W/"f-4051993719"
Vary: Accept-Encoding
set-cookie: ajenjo.session=s%3Adp0e_7-LR8CNxWdQsQaRSW_ZBUMdTJTp.Hdc6vbIw69kjIk%2FBy6hnqdAupIg7HSWquqhuBUpIg0c; Path=/; Expires=Fri, 18 Sep 2015 06:53:03 GMT; HttpOnly
Date: Tue, 18 Aug 2015 06:53:03 GMT
Connection: keep-alive
```

Para obtener el token se obtiene descomponiendo la cookie `ajenjo.session` obtenida. 

```http
set-cookie: ajenjo.session=s%3Adp0e_7-LR8CNxWdQsQaRSW_ZBUMdTJTp.Hdc6vbIw69kjIk%2FBy6hnqdAupIg7HSWquqhuBUpIg0c; Path=/; Expires=Fri, 18 Sep 2015 06:53:03 GMT; HttpOnly
```

```cookie
ajenjo.session=s%3Adp0e_7-LR8CNxWdQsQaRSW_ZBUMdTJTp.Hdc6vbIw69kjIk%2FBy6hnqdAupIg7HSWquqhuBUpIg0c
```

```
ajenjo.session
s%3Adp0e_7-LR8CNxWdQsQaRSW_ZBUMdTJTp.Hdc6vbIw69kjIk%2FBy6hnqdAupIg7HSWquqhuBUpIg0c
```

```
s%3Adp0e_7-LR8CNxWdQsQaRSW_ZBUMdTJTp.Hdc6vbIw69kjIk%2FBy6hnqdAupIg7HSWquqhuBUpIg0c
```

Decode

s:dp0e_7-LR8CNxWdQsQaRSW_ZBUMdTJTp.Hdc6vbIw69kjIk/By6hnqdAupIg7HSWquqhuBUpIg0c

s:**dp0e_7-LR8CNxWdQsQaRSW_ZBUMdTJTp**.Hdc6vbIw69kjIk/By6hnqdAupIg7HSWquqhuBUpIg0c

Sesión Token: dp0e_7-LR8CNxWdQsQaRSW_ZBUMdTJTp
