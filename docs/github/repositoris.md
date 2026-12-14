# Repositoris remots

Un **repositori remot** és una còpia del teu repositori allotjada en un servidor, com ara [GitHub](https://github.com/). Serveix per a tindre una còpia de seguretat i per a col·laborar amb altres persones.

## Crear el repositori en GitHub

1. Entra en GitHub i prem el botó **New repository**.
2. Posa-li el nom del projecte (per exemple `PI_P3`).
3. Deixa'l **públic** (GitHub Pages gratuït necessita repositoris públics).
4. Prem **Create repository**.

## Enllaçar el repositori local amb el remot

```bash
git remote add origin https://github.com/usuari/PI_P3.git
git branch -M main
git push -u origin main
```

| Comando | Per a què serveix |
|---------|-------------------|
| `git remote add origin <url>` | Registra el repositori remot amb el nom `origin` |
| `git push` | Puja els teus commits al remot |
| `git pull` | Descarrega i integra els canvis del remot |
| `git clone <url>` | Copia un repositori remot en el teu ordinador |

!!! info "Visual Studio Code"
    Tot açò també es pot fer de manera interactiva des del panell **Source Control** de *Visual Studio Code*: preparar arxius, fer commits i prémer **Sync Changes** per a pujar-los.

## Autenticació

GitHub ja no accepta la contrasenya del compte per a fer `git push` per HTTPS. Les opcions són:

- **Git Credential Manager** (ve amb Git per a Windows i obri el navegador per a iniciar sessió).
- Un **token d'accés personal** (*Personal Access Token*).
- Una **clau SSH**.

!!! danger "Mai pujes secrets"
    No pujes mai contrasenyes, tokens o arxius `.env` al repositori. Encara que després els esborres, **queden en l'historial**.
