# GitHub Pages

**GitHub Pages** és un servei gratuït de GitHub que publica llocs web estàtics directament des d'un repositori. Aquesta mateixa guia està publicada així.

## Publicar un lloc fet amb MkDocs

### 1. Crear el projecte

```bash
pip install mkdocs mkdocs-material
mkdocs new PI_P3
cd PI_P3
mkdocs serve
```

El servidor de desenvolupament queda accessible en <http://localhost:4000/> (port configurat amb `dev_addr` en `mkdocs.yml`).

### 2. Pujar el codi font

```bash
git init
git add .
git commit -m "Primer commit"
git remote add origin https://github.com/oxyump/PI_P3.git
git push -u origin main
```

### 3. Desplegar en la branca gh-pages

MkDocs inclou un comando que genera el lloc i el puja a la branca `gh-pages`:

```bash
mkdocs gh-deploy
```

Aquest comando:

1. Executa `mkdocs build` i genera el lloc en la carpeta `site/`.
2. Copia el contingut a la branca **`gh-pages`**.
3. Fa `push` d'aquesta branca a GitHub.

### 4. Configurar GitHub Pages

En el repositori de GitHub ves a **Settings → Pages** i en *Build and deployment* tria:

- **Source:** *Deploy from a branch*
- **Branch:** `gh-pages` / `(root)`

!!! success "Lloc publicat"
    Després d'un parell de minuts, el lloc estarà disponible en `https://usuari.github.io/nom-del-repositori/`.

!!! warning "Cada canvi necessita un nou desplegament"
    Si modifiques els arxius `.md`, recorda fer `git push` del codi font **i** tornar a executar `mkdocs gh-deploy` perquè la web publicada s'actualitze.

## Estructura del projecte

```text
PI_P3/
├── mkdocs.yml          # Configuració del lloc
└── docs/               # Arxius Markdown
    ├── index.md
    ├── referencies.md
    ├── css/extra.css
    ├── img/
    ├── git/
    └── github/
```
