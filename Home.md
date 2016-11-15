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
* Lance la aplicación
```
> node index.js
```
Para cambiar el código del cliente `client/client_side.js` , necesita instalar browserify
```
> npm install -g browserify
```
Y por cada cambio que haga, lance este comando:
```
> browserify client/client_side.js --standalone my_client > public/js/bundle.js
```
Esto actualizará `bundle.js` que lee el archivo `main.html`