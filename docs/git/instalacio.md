# Instal·lació i configuració

## Instal·lar Git

### Windows

Descarrega l'instal·lador des de [git-scm.com](https://git-scm.com/download/win) i segueix l'assistent. Inclou **Git Bash**, una terminal on pots executar els comandos de Git.

### Linux (Ubuntu / Debian)

```bash
sudo apt update
sudo apt install git
```

### macOS

```bash
brew install git
```

Per a comprovar que s'ha instal·lat bé:

```bash
git --version
```

!!! success "Instal·lació correcta"
    Si veus alguna cosa com `git version 2.47.0`, ja tens Git instal·lat.

## Configuració inicial

Abans del primer commit has de dir-li a Git **qui eres**. Aquesta informació apareixerà en cada commit que faces:

```bash
git config --global user.name "El teu nom"
git config --global user.email "el-teu-correu@example.com"
```

Altres opcions útils:

```bash
git config --global init.defaultBranch main   # (1)
git config --global core.editor "code --wait" # (2)
```

1. Fa que la branca principal dels repositoris nous es diga `main`.
2. Utilitza *Visual Studio Code* com a editor per als missatges de commit.

Pots revisar tota la configuració amb:

```bash
git config --list
```

!!! warning "Utilitza el mateix correu que en GitHub"
    Si el correu configurat no coincideix amb el del teu compte de GitHub, els teus commits no apareixeran vinculats al teu perfil.

## Llista de comprovació

- [x] Git instal·lat
- [x] Nom i correu configurats
- [ ] Compte de GitHub creat (ho veurem en [Repositoris remots](../github/repositoris.md))
