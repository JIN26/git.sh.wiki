## npm init 
```shell
 iniciar los paquetes de npm en el proyecto
 [-y] pone la configuracion por defecto del git
```
## npm config set
```shell
 [init-<atributo>] configuracion por defecto
 [init-author-name] "Tu Nombre" 
 [init-author-email "TuEmail@email.com"]
 [init-author-url] "https://tuWeb.com" 
 [init-license] "MIT" 
 [init-version] "0.0.1"
```
## npm install 
```shell
 Instala los paquetes del proyecto 
 [package] instala un paquete en especifico
 [package@latest] actualiza un paquete ya existente
 [-g] instalar un paquete global 
 [-0 package ] dependencia opcional 
 [package -dry-run] simula la instalación pero sin agregar ningún paquete
 si no hay ningún conflicto se procede a instalar de la manera convenciona
 [package@0.15.0 ]  Instalar la versión especifica de un paquete
 [package --save-dev] o [package -D] instalar en el entorno de desarrollo
 [package --save] instalada en produccion 
```
## npm start
```shell
inicia a correr los paquetes del proyecto
```
## npm list
```shell
lista los paquetes instalados
[-g --depth 0] o [-g]lista de dependencia globales 
```
## npm outdate
```shell
ver actualizaciones disponibles
```
## npm audit
```shell
Da una auditoria de los paquetes del profecto y mientras las vulnerabilidades y posibles bugs
[fix] auditoria y actualizacion de paquetes
[fix --force] auditoria y actualizacion incluyendo los sub paquetes
[--json] ver una auditoría en formato json
```
## npm uninstall package
```shell
desinstalar el paquete nombrado
nota: se suele usar el comando 
rm -rf node_modules/
y luego instalar todo de nuevo para tener un proyecto mas limpio
```
## npm run 
```shell
 [personalizable]se puede crear comandos en package.js
 [build]se ven los archivos instalados
 [build --dd] un detalle completo y posibles fallas
```
## npm ci
```shell
 compara package.js con package-lock.js
```
## npm link
```shell
 enlace local del paquete creado
```
## npm adduser
```shell
 ingresar a tu usuario de npm
```
## npm version 1.1.0
```shell
 actualizacion de la version del paquete local
```
## npm publish
```shell
 publicar el codigo en npm y volverlo global
```
## npx create-react-app
```shell
[repositorio] se activa el package react
```