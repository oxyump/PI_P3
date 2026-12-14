# Branques

Una **branca** és una línia de desenvolupament independent. Permet treballar en una funcionalitat nova sense tocar el codi que ja funciona en la branca principal (`main`).

## Treballar amb branques

```bash
git branch                  # Llistar branques
git branch formulari        # Crear la branca "formulari"
git switch formulari        # Canviar a la branca "formulari"
git switch -c capçalera     # Crear i canviar en un sol pas
```

## Fusionar branques

Quan la funcionalitat està acabada, tornes a `main` i fusiones la branca:

```bash
git switch main
git merge formulari
git branch -d formulari     # Esborrar la branca, ja no cal
```

!!! note "Fast-forward"
    Si en `main` no hi ha commits nous des que vas crear la branca, Git simplement *avança* el punter de `main`. Això s'anomena fusió **fast-forward** i no crea cap commit de fusió.

## Conflictes

Un conflicte apareix quan dues branques modifiquen **la mateixa línia** d'un arxiu. Git marca la zona en conflicte així:

```html
<<<<<<< HEAD
<h1>Benvinguts</h1>
=======
<h1>Hola a tots</h1>
>>>>>>> formulari
```

Per a resoldre'l:

1. Edita l'arxiu i deixa només la versió correcta.
2. Esborra les marques `<<<<<<<`, `=======` i `>>>>>>>`.
3. Prepara l'arxiu amb `git add`.
4. Acaba amb `git commit`.

!!! warning "Compte amb els conflictes"
    No faces `git add` d'un arxiu que encara té les marques de conflicte: les pujaries tal qual al repositori.

!!! abstract "Resum"
    - Crea una branca per a cada funcionalitat.
    - Fes commits xicotets i freqüents.
    - Fusiona en `main` només quan la funcionalitat funcione.
