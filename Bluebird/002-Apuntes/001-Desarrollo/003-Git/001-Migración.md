
```bash
# Clonar el repositorio origen como espejo
git clone --mirror https://dev.azure.com/Organizacion/Sistemas/_git/RepoOrigen

# Entrar al directorio del repositorio clonado
cd RepoOrigen.git

# Empujar todo el contenido al nuevo repositorio destino
git push --mirror https://dev.azure.com/Organizacion/P80%20Common%20Intranet/_git/com-bbx-azure
```

```bash
# Añadir el repositorio destino como remoto adicional
git remote add destino "https://dev.azure.com/Organizacion/P80%20Common%20Intranet/_git/com-bbx-azure"

# Empujar solo ramas y tags (omite refs/pull/* que Azure no permite escribir)
git push destino "refs/heads/*:refs/heads/*"
git push destino "refs/tags/*:refs/tags/*"
```
