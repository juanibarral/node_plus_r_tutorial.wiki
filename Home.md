## Bienvenido al tutorial para user R y NodeJS en un ejemplo de clustering!

### Configuración de R
Estando en R o RStudio instale RJSONIO
```
> install.packages("RJSONIO")
```
Instale y configure Rserve
```
> install.packages("Rserve)
> require("Rserve")
> Rserve()
```
Si le sale este error `Fatal error: you must specify '--save', '--no-save' or '--vanilla'`, lance Rserve asi:
```
> Rserve(args='--vanilla')
```
Para terminar el servicio de Rserve, debe instalar el paquete RSclient y apagar el servicio así:
```
> require("RSclient")
> c <- RSconnect()
> RSshutdown(c)
```
### Configuración de NodeJS
* Baje el código de github 

* Instale todas las dependencias
```
> npm install
```
* Instale browserify
```
> npm install -g browserify
```
* Genere `bundle.js`
```
> browserify client/client_side.js --standalone my_client > public/js/bundle.js
```
* Lance la aplicación
```
> node index.js
```
### Despliegue
Para desplegar la aplicación, abra un explorador web y vaya a la dirección `http://localhost:4000`. Una vez abierta, de click en `get data` y espere un momento mientras el servidor envía los datos al cliente para renderizarlos. Una vez renderizados, haga click en `cluster data` para que el servidor se comunique con R para hacer el clustering de los datos. 

#### Debug
Para hacer debug de la aplicación, puede utilizar el debugger del navegador. En Chrome, haga click derecho en cualquier parte de la página y de click en `inspect`.

En el caso del servidor, los mensajes de error deben aparecer en la consola de comandos

### Edición de código
Para cambiar el código del cliente `client/client_side.js` , necesita instalar browserify
```
> npm install -g browserify
```
Y por cada cambio que haga, lance este comando y luego vuelva a lanzar la aplicación:
```
> browserify client/client_side.js --standalone my_client > public/js/bundle.js
> node index.js
```
Esto actualizará `bundle.js` que lee el archivo `main.html`