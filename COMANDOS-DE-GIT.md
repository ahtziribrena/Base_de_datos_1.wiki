# _COMANDOS DE GIT_
##    git config
Uno de los comandos más usados en git es git config, que puede ser usado para establecer
una configuración específica de usuario, como sería el caso del email, un algoritmo preferido
para diff, nombre de usuario y tipo de formato, etc... Por ejemplo, el siguiente comando se usa
para establecer un email:

git config --global user.email sam@google.com 
## git init
Este comando se usa para crear un nuevo repertorio GIT:

> _git init_
## git add
Este comando puede ser usado para agregar archivos al index. Por ejemplo, el siguiente
comando agrega un nombre de archivo temp.txt en el directorio local del index:

> _git add temp.txt_> 
## git clone
Este comando se usa con el propósito de revisar repertorios. Si el repertorio está en un
servidor remoto se tiene que usar el siguiente comando:

> _git clone alex@93.188.160.58:/path/to/repository_

Pero si estás por crear una copia local funcional del repertorio, usa el comando:

> _git clone /path/to/repository_
## git commit
El comando commit es usado para cambiar a la cabecera. Ten en cuenta que cualquier
cambio comprometido no afectara al repertorio remoto. Usa el comando:

> _"git commit –m “Message to go with the commit here”_
## git status
Este comando muestra la lista de los archivos que se han cambiado junto con los archivos que
están por ser añadidos o comprometidos.

> _git status_
## git push
Este es uno de los comandos más básicos. Un simple push envía los cambios que se han
hecho en la rama principal de los repertorios remotos que están asociados con el directorio
que está trabajando. Por ejemplo:

> _git push origin master_
## git checkout
El comando checkout se puede usar para crear ramas o cambiar entre ellas. Por ejemplo, el
siguiente comando crea una nueva y se cambia a ella:

> _command git checkout -b <banch-name>_

Para cambiar de una rama a otra solo usa:

> _git checkout <branch-name>_
## git remote
El comando git se usa para conectar a un repositorio remoto. El siguiente comando muestra
los repositorios remotos que están configurados actualmente:

> _git remote -v_

Este comando te permite conectar al usuario con el repositorio local a un servidor remoto:

> _git remote add origin <93.188.160.58>_
## git branch
Este comando se usa para listar, crear o borrar ramas. Para listar todas las ramas se usa:

> _git branch_

para borrar la rama:

> _git branch -d <branch-name>_
## git pull
Para poder fusionar todos los cambios que se han hecho en el repositorio local trabajando, el
comando que se usa es:
> _git pull_
## git merge
Este comando se usa para fusionar una rama con otra rama activa:

> _git merge <branch-name>_
## git diff
Este comando se usa para hacer una lista de conflictos. Para poder ver conflictos con el
archivo base usa:

> _git diff --base <file-name>_

El siguiente comando se usa para ver los conflictos que hay entre ramas que están por ser
fusionadas para poder fusionarlas sin problemas:

> _git diff <source-branch> <target-branch>_

Para solo ver una lista de todos los conflictos presentes usa:

> _git diff_
## git tag
Etiquetar se usa para marcar commits específicos con asas simples. Por ejemplo:

> _git tag 1.1.0 <instert-commitID-here_
## git log
Ejecutar este comando muestra una lista de commits en una rama junto con todos los detalles.
Por ejemplo:

> _commit 15f4b6c44b3c8344caasdac9e4be13246e21sadw_

> _Author: Alex Hunter <alexh@gmail.com>_

> _Date: Mon Oct 1 12:56:29 2016 -0600_
## git reset
Para resetear el index y el directorio que está trabajando al último estado comprometido se
usa este comando:

> _git reset - -hard HEAD_
## git rm
Este comando se puede usar para remover archivos del index y del directorio que está
trabajando:

> _git rm filename.txt_
## git stash
Este es uno de los comandos menos conocidos, pero ayuda a salvar cambios que no están
por ser comprometidos inmediatamente, pero temporalmente:

> _git stash_
## git show
Se usa para mostrar información sobre cualquier objeto git. Por ejemplo:

> _git show_
## git fetch
Este comando le permite al usuario buscar todos los objetos de un repositorio remoto que
actualmente no reside en el directorio local que está trabajando. Por ejemplo:

> _git fetch origin_
## git ls-tree
Para ver un objeto de árbol junto con el nombre y modo de cada uno de ellos, y el valor blob ́s
SHA-1, se usa:
> _git ls-tree HEAD_
## git cat-file
Usando el valor SHA-1, se puede ver el tipo de objeto usando este comando. Por ejemplo:

> _git cat-file –p d670460b4b4aece5915caf5c68d12f560a9fe3e4_
## git grep
Este comando le permite al usuario buscar en los árboles de contenido cualquier frase o
palabra. Por ejemplo, para buscar por www.tupaginaweb.com en todos los archivos se usaría:

> _git grep “www.tupaginaweb.com”_
## gitk
Este es la interfaz gráfica para un repositorio local que puede invocar escribiendo y
ejecutando:

> _gitk_
## git instaweb
Con este comando un servidor web puede correr interconectado con el repositorio local. Un
navegador web también está automáticamente dirigido a el:

> _git instaweb –http=webrick_
## git gc
Para optimizar el repositorio por medio de una recolección de basura, que limpiara archivos
innecesarios y los optimizara, usa:
> _git hc_
## git archive
Este comando le permite al usuario crear archivos zip o tar que contengan los constituyentes
de un solo árbol de repositorio:

> _git archive – -format=tar master_
## git prune
Con este comando los objetos que no tengan ningún puntero entrante serán eliminados:

> _git prune_
## git fsck
Para poder hacer un chequeo de integridad del sistema de archivos git, usa este comando.
Cualquier objeto corrompido será detectado:

> _git fsck_
## git rebase
Este comando se usa para la re aplicación de los compromisos en otra rama. Por ejemplo:

> _git rebase master_
***
