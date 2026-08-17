Si ya estaba y hay que cambiar configuración:
```bash
git config -f .gitmodules submodule."nombre-de-la-carpeta".branch nombre-de-la-rama
```

Agregando submodulo
```bash
git submodule add -b nombre-de-la-rama ../repo-hijo src/packages/nombre-de-la-carpeta

git submodule add -b nombre-de-la-rama URL carpetaRepo
```

Cargar submodulos.
```bash
git submodule update --init --recursive
```

Cambio de repositorio del submodulo:
```bash
git config -f .gitmodules submodule."nombre-de-la-carpeta".url ../nuevo-repo-actualizado
```

Al modificar es necesario sincronizar par que git lo sepa
```bash
git submodule sync
```
