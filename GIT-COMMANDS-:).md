# Git Commands


- CREAR RAMA NUEVA
 > $ git checkout -b [name_of_your_new_branch] (crea nueva rama local)
 > $ git push origin [name_of_your_new_branch] (la sube a repositorio remoto)

- $git add nombreArchivo 
  $git commit --amend : agregar cambio a otro commit y permite cambiar -m

- $git checkout nombreArchivo : recetea archivo que no está aún en working area (no se hizo git add nombreArchivo) a como estaba en el repositorio

- $git log --stat: que archivos fueron modificados en el último commit

- Para COPIAR un COMMIT de una branch a otra: 
    - 1. sobre rama donde esta commit que queres copiar $git log (copiar hash de commit que queres copiar)
    - 2. $git checkout ramaACopiarCommit
    - 3. $git cherry-pick hashCommit

- Para BORRAR COMMIT
    - $git reset --soft hashAlQueQueresVolver (SOFT quedan los cambios del commit borrado por commitear)
    - $git reset hashAlQueQueresVolver (los cambios del commit borrado quedan para add)
    - $git reset --hard hashAlQueQueresVolver (HARD borra cambios y deja limpio el working directory)

- $ git diff hash1 hash2 : Para ver DIFERENCIAS entre commits

- $ git reflog : historial completos de la branchs incluidos amends

- $ git push origin -f : fuerza el push

- Para VOLVER COMMIT
    - $git reset --hard hashAlQueQueresVolver (HARD borra cambios y deja limpio el working directory) 
    - $git git push origin -f