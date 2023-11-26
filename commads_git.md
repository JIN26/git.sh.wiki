
# Commands git    
***
## git help
```shell
 commands help
```
## git --version
```shell
 ver la version del git
```
## git config --global alias.l "log" 
```shell
 crea un alias para usar los commands mas rapido 
```
## git config 
```shell
 muestra las configuracions
 [-l] user configuration characteristics
 [--global] use global config file
 [user.name "JIN26"] git username
 [user.email "Angelmantilla26@gmail.com] git email
```
## git init 
```shell
 iniciar un repositorio
```
## git clone 
```shell
 clonar un repositorio
```
## git add  
```shell 
 agregar un archivo al especifico al repositorio
 [.][-A][--all] agregar todos
 [*.md] agregar un y tipo de archivo al repositorio
```
## git reset 
```shell
 reiciar el git
 [nombre.md] quitar un archivo del repositorio
 [--soft id] se ubica en el historico de el commit sin borrar nada
 [--hard id] se mueve al punto dl commit del id
```
## git --mixed id 
```shell
 se ubica en el historico del commit pero
 borrando todos los commit de hay en adelante
```
## git revest 
```shell
 retrocede los cambios de un commit
 [--no-commit] retocede los cambios pero sin
 dejar un commit de registro
```
## git status 
```shell 
 muestra el estado actual de los archivos
```
## git diff 
```shell
 muestra los cambios entre commit
 [HEAD~num HEAD]numero del commit para
 comparar contando del ultimo (q para salir)
```
## git show 
```shell
 muestra los cambios de un archibo
```
## git checkout 
```shell
 retorna un cambio al punto de commit
 [rama] te ubica en la rama de tu proyecto
 [-b nuevaRama] crea y te ubica en la nueva rama
```
## git merge 
```shell
 [nuevaRama] para unir una rama con el proyecto principal
 (cuando no existe conflicto)
 [origin nuevaRama --allow-unrelated-histories]
 (cuando exite un conflicto o las historias no son compatibles)
```
## git log 
```shell
 registro de commit
 [--stat]muestra los cambios expecificos
 [--graph]muestra los cambios con graficos
```
## git reflog 
```shell
 registro interno de todos los
 commit incluyendo los borrados
```
## git log --oneline --decorate --all --graph 
```shell    
 una forma mas resumida de mas visual del
 historial de commit y donde nos encontramos
```
## git commit 
```shell
[-m "name"] guardado de cambios
[--amend -m "name"] rectificación del commit
[-a] agrega las modificaciones al commit
```
## git mv <Move or rename a file, directory or symlink>
```shell
 git mv [-v] [-f] [-n] [-k] [-r] README.md path
 git mv [-v] [-f] [-n] [-k] [-r] README.md NewName.md
 git mv [-v] [-f] [-n] [-k] [-r] <source> <destination>
 git mv [-v] [-f] [-n] [-k] [-r] <source> ... <destination directory>

 -f, --force
   Force renaming or moving of a file even if the target exists

 -k
    Skip move or rename actions that would lead to an error condition.
    An error happens when a source is neither existing nor controlled by Git, 
 nor when it would overwrite an existing file unless -f is given.

 -n, --dry-run
    Do nothing; only show what would happen

 -v, --verbose
    Report the names of files as they are moved.
```
## git rm README.md 
```shell
 para borrar un archivo
 [--cached] lo borra del cache
```
## git branch nuevaRama 
```shell    
 crea una difurcación del proyecto
 [-d nuevaRama] para eliminar una rama
```
## git tag  
```shell
 [version_1.0.0] crea una etiqueta
 [-a verision_1.0.0 id -m "version inicial"]
 crea una etiqueta y se le agrega un mensaje sin
 no pones el id se ubica en la ultima locacion
 [-d nameTag] elimina la etiqueta
```
## git remote =
```shell 
 [add origin https://github.com/JIN26/Plazi.git]
 agrega la ruta de destino
 [set-url] cambiar la url
```
## git push 
```shell
 [-u origin master] se sube en la rama master
```
## git pull
```shell 
 unir ramificaiones en diferentes
 puntos del proyecto
 [origin master --allow-unrelated-histories]
 fuciona conflictos de diferencia de commit
```
## git fetch 
```shell
 actualiza el repositorio local
 con el del servidor
```
## git switch =
```shell
 [-] cambia la ultima accion ejecutada
```
***