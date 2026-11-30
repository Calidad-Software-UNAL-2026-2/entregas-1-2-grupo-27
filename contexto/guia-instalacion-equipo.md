# Guía de instalación para el equipo — Grupo 27

> Para quien va a descargar los repositorios por primera vez. Se tarda unos 15 minutos.
> Creada: 2026-11-29.

## 0. Qué vamos a tener al final

El proyecto vive en **dos repositorios distintos** en GitHub:

| Repositorio | Para qué | ¿Se edita? |
|---|---|---|
| `entregas-1-2-grupo-27` (principal) | Plantillas de issues, workflows, `docs/`, plantillas de la wiki | **No.** Solo se consulta |
| `entregas-1-2-grupo-27.wiki` (wiki) | Todas las páginas de la entrega (`01-…`, `02b-…`, `E2-…`) | **Sí.** Aquí se trabaja |

La wiki se clona **dentro** de la carpeta del repo principal, con el nombre `wiki`:

```
calidad-software/
└── entregas-1-2-grupo-27/          ← repo principal (solo lectura)
    ├── .github/                    ← formularios de issues y workflows
    ├── docs/
    ├── scripts/
    ├── wiki-plantillas/
    ├── README.md
    ├── contexto/                   ← contexto en Markdown (llega con el clone)
    │   └── Clases/                 ← material de clase: se descomprime de Clases.zip (sección 6)
    └── wiki/                       ← repo de la WIKI: aquí se edita
```

Son dos repositorios git independientes, uno dentro del otro. **No es un submódulo.** Cada uno tiene
su propio historial, sus propios commits y su propio `push`.

---

## 1. Instalar Git

Si `git --version` ya responde, salta a la sección 2.

| Sistema | Comando |
|---|---|
| macOS | `xcode-select --install` (o `brew install git`) |
| Windows | `winget install --id Git.Git -e` (o el instalador de <https://git-scm.com/download/win>) |
| Ubuntu / Debian | `sudo apt update && sudo apt install git -y` |
| Fedora | `sudo dnf install git -y` |

## 2. Instalar el CLI de GitHub (`gh`)

### macOS

Con [Homebrew](https://brew.sh):

```bash
brew install gh
```

### Windows

En PowerShell o en la terminal de Windows:

```powershell
winget install --id GitHub.cli -e
```

Otra opción es el instalador `.msi` de <https://cli.github.com>. **Cierra y vuelve a abrir la terminal**
después de instalar.

### Ubuntu / Debian

Repositorio oficial de GitHub CLI:

```bash
(type -p wget >/dev/null || (sudo apt update && sudo apt install wget -y)) \
  && sudo mkdir -p -m 755 /etc/apt/keyrings \
  && out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
  && cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
  && sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
  && sudo mkdir -p -m 755 /etc/apt/sources.list.d \
  && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
     | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
  && sudo apt update \
  && sudo apt install gh -y
```

### Fedora

```bash
sudo dnf install gh -y
```

> Si algo falla, la guía oficial está en <https://github.com/cli/cli#installation>.

Comprueba que quedó instalado:

```bash
gh --version
```

## 3. Iniciar sesión con tu cuenta de GitHub

```bash
gh auth login
```

Responde así:

1. *Where do you use GitHub?* → **GitHub.com**
2. *What is your preferred protocol for Git operations?* → **HTTPS**
3. *Authenticate Git with your GitHub credentials?* → **Yes**. Así `git push` usa tu cuenta sin pedir
   contraseña.
4. *How would you like to authenticate?* → **Login with a web browser**. Copia el código que aparece,
   pégalo en el navegador y autoriza.

Después dale permiso para el **GitHub Project** del equipo (Registro de Requisitos, Riesgos, Roadmap,
Plan de Medición):

```bash
gh auth refresh -s project
```

Comprueba que todo está bien:

```bash
gh auth status          # debe decir "Logged in to github.com account <tu-usuario>"
                        # y en "Token scopes" debe aparecer 'project'
```

> **Usa tu propia cuenta, siempre.** La rúbrica califica "Evidencias en repositorio": el historial debe
> mostrar quién hizo qué. Si en tu computador hay más de una cuenta, revisa cuál está activa con
> `gh auth status` y cambia con `gh auth switch`.

## 4. Configurar tu identidad en Git

Los commits de la wiki se atribuyen según el nombre y el correo configurados en Git. Si el correo no
coincide con tu cuenta de GitHub, **tus commits no aparecen a tu nombre**.

```bash
git config --global user.name  "Tu Nombre"
git config --global user.email "TU_ID+tu-usuario@users.noreply.github.com"
```

Para no exponer tu correo personal, usa el correo `noreply` de GitHub. Está en GitHub → *Settings* →
*Emails* → "Keep my email addresses private". Si prefieres, también sirve el correo con el que te
registraste en GitHub.

## 5. Descargar y anidar los repositorios

### macOS / Linux

```bash
# 1. Carpeta del curso (elige la ruta que quieras)
mkdir -p ~/code/calidad-software
cd ~/code/calidad-software

# 2. Repo principal
gh repo clone Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27
cd entregas-1-2-grupo-27

# 3. Wiki, DENTRO del repo principal, en la carpeta "wiki"
git clone https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27.wiki.git wiki
```

### Windows (PowerShell)

```powershell
mkdir $HOME\code\calidad-software -Force
cd $HOME\code\calidad-software

gh repo clone Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27
cd entregas-1-2-grupo-27

git clone https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27.wiki.git wiki
```

> El `.gitignore` del repo principal ya excluye `wiki/`, `contexto/Clases/` y `contexto/Clases.zip`.
> Por eso `git status` no los muestra como pendientes.

### Comprobación

```bash
git -C . remote -v       # → .../entregas-1-2-grupo-27.git
git -C wiki remote -v    # → .../entregas-1-2-grupo-27.wiki.git
git status               # en el repo principal: no debe aparecer "wiki/"
```

### Si ya tenías un clon con el nombre viejo

El repo se renombró de `entrega1-…` a `entregas-1-2-grupo-27`. Actualiza el remoto y la carpeta de la
wiki:

```bash
git remote set-url origin https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27.git
git -C wiki remote set-url origin https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27.wiki.git
```

## 6. La carpeta `contexto/`

`contexto/` tiene el contexto del proyecto en Markdown: estado, plan de trabajo, excepciones del
profesor y rúbricas. **Llega con el `clone`.**

La única excepción es **`contexto/Clases/`**, con las diapositivas en PDF y su versión en Markdown.
Pesa unos 12 MB y no se sube a GitHub (el repo es público). Se comparte por aparte como
**`Clases.zip`**: pídeselo a Samuel Andrade y descomprímelo **dentro de `contexto/`**, de modo que
quede `contexto/Clases/…`.

```bash
# macOS / Linux (con Clases.zip en tu carpeta de Descargas)
unzip ~/Downloads/Clases.zip -d contexto/
```

```powershell
# Windows (PowerShell)
Expand-Archive $HOME\Downloads\Clases.zip -DestinationPath contexto\
```

Comprueba que quedó bien: debe existir `contexto/Clases/SQ_Sesion13_GQM.md`, y los enlaces de
`contexto/indice-material-curso.md` deben abrir.

## 7. Cómo trabajar en la wiki todos los días

Se puede editar desde la web (pestaña **Wiki** → *Edit*) o en local. Las dos opciones escriben en el
mismo repositorio. En local:

```bash
cd wiki
git pull                 # 1. SIEMPRE antes de empezar: trae lo que hicieron los demás

# 2. edita las páginas (.md) en tu editor

git add 02e-Requisitos-Interfaz.md
git commit -m "docs(02e): agrega interfaces con IA, antifraude y pasarela de pagos"
git pull --rebase        # 3. trae cambios recientes antes de subir
git push                 # 4. sube
```

Reglas del equipo:

- **Avisa en el chat qué página vas a editar.** Si dos personas editan la misma página a la vez, una
  de las dos tendrá un conflicto.
- **Un commit por cambio lógico**, con un mensaje que diga qué hiciste. Es la evidencia que se califica.
- **Revisión cruzada:** cuando revises la página de otra persona, deja un commit o un comentario que lo
  diga, por ejemplo `Revisión: 04b-Declaracion-Alcance — corrige restricciones`.
- **Convención del modelo verbal (`01`):** lo que no está en cursiva es el enunciado original del
  profesor y **no se edita**. Todo lo que agrega el equipo va en _cursiva_.
- Las páginas molde (`07b-Molde-…`, `E2-03a-Molde-…`) y las de referencia (`02a`, `04a`) **no se
  modifican**. Toda página nueva se agrega a `_Sidebar.md` y al índice de `04b`.

### Si `git pull` o `git push` dicen que hay conflicto

```bash
git status                       # muestra los archivos en conflicto
# abre el archivo y busca las marcas <<<<<<< ======= >>>>>>>
# deja la versión correcta (o combina ambas) y borra las marcas
git add <archivo>
git rebase --continue            # si venías de "git pull --rebase"
git push
```

Si tienes dudas, **no uses `git push --force`**: pregunta antes en el chat.

## 8. Issues y Project con `gh`

Los requisitos, riesgos, actividades, características y medidas son **issues**. Cada uno se crea con su
formulario, y **cada quien crea los suyos desde su cuenta**.

```bash
# Ver los issues del repo
gh issue list -R Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27

# Crear un issue usando el formulario (abre el navegador con el formulario de la plantilla)
gh issue create -R Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27 --web

# Ver un issue y dejar un comentario de revisión cruzada
gh issue view 12 -R Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27
gh issue comment 12 -R Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27 --body "Revisión: criterios de aceptación verificables. OK."

# Abrir el Project del equipo en el navegador
gh project view 22 --owner Calidad-Software-UNAL-2026-2 --web
```

> Usa `--web` para crear issues: los formularios (dropdowns y campos obligatorios) solo se ven completos
> en el navegador. Después de crear un requisito o una medida, **asígnale su issue padre** (panel derecho
> → *Relationships* → *Add parent*).

## 9. Opcional: VS Code

Abre en VS Code la carpeta `entregas-1-2-grupo-27`. En la pestaña *Source Control* aparecen los dos
repositorios por separado (el principal y `wiki`), y puedes hacer commit y push de la wiki desde ahí.

## Resumen rápido

```bash
# Una sola vez
brew install gh                    # o winget / apt, según tu sistema
gh auth login                      # GitHub.com → HTTPS → Yes → navegador
gh auth refresh -s project
git config --global user.name  "Tu Nombre"
git config --global user.email "TU_ID+tu-usuario@users.noreply.github.com"
gh repo clone Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27
cd entregas-1-2-grupo-27
git clone https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27.wiki.git wiki
unzip ~/Downloads/Clases.zip -d contexto/     # material de clase (pedir el zip)

# Cada vez que trabajes
cd wiki && git pull
# … editar …
git add . && git commit -m "docs(<página>): <qué cambiaste>"
git pull --rebase && git push
```
