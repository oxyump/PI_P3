# Comandos bàsics

En aquesta secció veurem el flux de treball diari amb Git.

## Crear un repositori

Situa't en la carpeta del projecte i executa:

```bash
git init
```

Això crea una carpeta oculta `.git` on Git guarda tot l'historial.

!!! danger "No esborres la carpeta .git"
    Si esborres la carpeta `.git` **perds tot l'historial** del projecte. Els arxius actuals es queden, però no podràs tornar a cap versió anterior.

## El cicle bàsic: status, add i commit

```bash
git status                    # Veure l'estat dels arxius
git add index.html            # Preparar un arxiu concret
git add .                     # Preparar tots els canvis
git commit -m "Afig pàgina d'inici"
```

| Comando | Què fa |
|---------|--------|
| `git status` | Mostra quins arxius han canviat i quins estan preparats |
| `git add <arxiu>` | Passa els canvis a l'àrea de preparació |
| `git commit -m "missatge"` | Guarda els canvis preparats en l'historial |
| `git log --oneline` | Mostra l'historial de commits resumit |
| `git diff` | Mostra les diferències encara no preparades |

!!! tip "Bons missatges de commit"
    Escriu missatges curts i en imperatiu que expliquen **què** fa el canvi: *"Afig formulari de contacte"* és millor que *"canvis"*.

## Ignorar arxius

Crea un arxiu `.gitignore` en l'arrel del projecte amb els arxius que Git no ha de seguir:

```text
node_modules/
.env
*.log
site/
```

## Desfer canvis

??? example "Exemples per a desfer canvis (fes clic per a obrir)"
    ```bash
    # Descartar els canvis d'un arxiu que encara no has preparat
    git restore index.html

    # Traure un arxiu de l'àrea de preparació
    git restore --staged index.html

    # Crear un commit nou que desfà un commit anterior
    git revert a1b2c3d
    ```

Per a eixir de la vista de `git log` prem la tecla ++q++.
