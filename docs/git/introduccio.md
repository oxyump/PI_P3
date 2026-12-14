# Què és Git

**Git** és un *sistema de control de versions distribuït*. Va ser creat l'any **2005** per *Linus Torvalds* per a gestionar el desenvolupament del nucli de Linux, i avui és l'eina de control de versions més utilitzada del món.

## Què és el control de versions?

Un sistema de control de versions guarda **cada canvi** que fas en els arxius d'un projecte. Gràcies a això pots:

1. Veure qui ha canviat què i quan.
2. Recuperar qualsevol versió anterior.
3. Treballar en paral·lel en diverses funcionalitats.
4. Combinar el treball de diverses persones.

!!! question "I no puc fer còpies de la carpeta?"
    Pots, però acabaràs amb carpetes com `projecte_final`, `projecte_final2` i `projecte_final_DEFINITIU`. Git ho fa de manera ordenada, ocupa menys espai i et diu exactament què ha canviat entre versions.

## Les tres zones de Git

Quan treballes amb Git, els arxius passen per tres zones:

| Zona | Nom en anglés | Descripció |
|------|---------------|------------|
| Directori de treball | *Working directory* | Els arxius que edites |
| Àrea de preparació | *Staging area* | Els canvis que vols guardar en el pròxim commit |
| Repositori | *Repository* | L'historial de commits guardats |

![Les tres zones de Git](../img/flux-git.svg)

## Git no és GitHub

És una confusió molt habitual:

- **Git** és el programa que s'instal·la en el teu ordinador i guarda l'historial.
- **GitHub** és un servei web on pots allotjar els teus repositoris de Git i compartir-los.

!!! note "Alternatives a GitHub"
    GitHub no és l'única opció. També existeixen ~~serveis obsolets~~ altres plataformes actuals com [GitLab](https://gitlab.com/) o [Bitbucket](https://bitbucket.org/), que també funcionen amb Git.
