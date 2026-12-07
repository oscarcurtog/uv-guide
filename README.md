# Arranca un proyecto Python con uv

Guía en español para fijar la versión de Python, gestionar dependencias y reproducir un entorno en la terminal, Cursor, VS Code o JupyterLab.

## Empieza aquí

Instala uv con el método de tu sistema y ejecuta este ejemplo en una carpeta nueva. [Instalación oficial](https://docs.astral.sh/uv/getting-started/installation/).

```bash
uv init mi_proyecto
cd mi_proyecto
uv python pin 3.12
uv sync
uv run python --version
```

El paso `uv sync` prepara el entorno y crea o actualiza `uv.lock`. Guarda `pyproject.toml`, `.python-version` y `uv.lock` para que otra persona pueda ejecutar `uv sync --locked` al clonar el proyecto. [Guía de proyectos](https://docs.astral.sh/uv/guides/projects/).

## 0 · Instala **uv** (hazlo **una vez** por máquina)

Elige el método que mejor encaje con tu sistema. La forma de añadir uv al PATH y actualizarlo depende del método de instalación.

| Sistema                        | Método recomendado      | Comando                                                                                                   |
| ------------------------------ | ----------------------- | --------------------------------------------------------------------------------------------------------- |
| **macOS / Linux**              | Installer *stand-alone* | `curl -LsSf https://astral.sh/uv/install.sh \| sh`                                                        |
| **Windows 10/11 (PowerShell)** | Installer *stand-alone* | `(Invoke-WebRequest -Uri "https://astral.sh/uv/install.ps1" -UseBasicParsing).Content \| pwsh -Command -` |
| **Windows 10/11 (CMD)**        | Installer CMD           | `curl -sSf https://astral.sh/uv/install.cmd \| cmd`                                                       |
| **Windows Store / sin Admin**  | WinGet                  | `winget install --id=astral-sh.uv -e`                                                                     |
| **Todos los sistemas**         | **pipx** (venv aislado) | `pipx install uv`                                                                                         |
| **macOS / Linux**              | Homebrew                | `brew install uv`                                                                                         |
| **Windows**                    | Scoop                   | `scoop install main/uv`                                                                                   |

**Comprueba la instalación:**

```bash
uv --version     # p. ej. “uv 0.7.13”
uv self update   # para instalaciones compatibles con la actualización automática
```

---

## 1 · Crea la carpeta y el repositorio

```bash
mkdir mi_proyecto && cd mi_proyecto
git init -b main
uv init           # crea la estructura inicial del proyecto
```

---

## 2 · Gestiona la versión de Python

```bash
uv python install 3.12   # descarga CPython 3.12 (una sola vez)
uv python pin 3.12       # fija la versión para el proyecto (.python-version)
```

---

## 3 · Añade dependencias

```bash
uv add fastapi                     # dependencias de producción
uv add pytest ruff --dev           # dependencias de desarrollo
uv add "gradio[all]" --dev         # extras opcionales
# uv sync instala el proyecto en modo editable si está configurado como paquete
```

`uv add` actualiza `pyproject.toml`, refresca `.venv` y re-genera `uv.lock` de una sola vez.

---

## 4 · Bloquea y sincroniza el entorno

```bash
uv lock               # genera/actualiza uv.lock (foto exacta de deps)
uv sync --locked      # replica exactamente lo del lockfile
```

Ejecuta siempre estos pasos antes de hacer *commit* o en CI.

---

## 5 · Comandos de trabajo diario

```bash
uv run main.py                  # ejecuta tu app dentro de .venv
uv run -m pytest -q             # tests
uv pip tree                     # árbol de dependencias
uv pip check                     # comprueba dependencias instaladas incompatibles o ausentes
uv tool install ruff            # CLI global aislada (sustituye a pipx)
uvx --from httpie http --version # ejecuta una herramienta sin añadirla al proyecto
```

---

## 6 · Flujo especial para **Cursor / VS Code**

1. Cursor detecta `.venv` automáticamente.
2. `tasks.json`:

```jsonc
{
  "version": "2.0.0",
  "tasks": [
    { "label": "Run app", "type": "shell", "command": "uv run main.py" },
    { "label": "Tests",   "type": "shell", "command": "uv run -m pytest", "group": "test" }
  ]
}
```

3. En `launch.json`: `"program": "uv", "args": ["run", "main.py"]`.

---

## 7 · Flujo especial para **JupyterLab**

```bash
uv add jupyterlab ipykernel --dev
uv run python -m ipykernel install --user --name=mi_proyecto
uv run jupyter lab
```

En celdas puedes incluir:

```python
# uv: requires = ["pandas", "seaborn"]
```

---

## 8 · Herramientas externas (opcional)

### AWS CLI

| SO          | Pasos                                                                                                                           |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Windows** | Descargar MSI ↗️ e instalar                                                                                                     |
| **macOS**   | `curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg" && sudo installer -pkg AWSCLIV2.pkg -target /`              |
| **Linux**   | `curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" && unzip awscliv2.zip && sudo ./aws/install` |

Configura credenciales:

```bash
aws configure --profile your-profile-name
```

> **Otras CLI** (GCloud, Azure) — instalar y configurar según políticas internas.

---

## 9 · Variables de entorno & Secrets

```bash
# .env de ejemplo
ERASER_API_KEY=…
AWS_PROFILE=your-profile-name

LLM_PROVIDER=aws      # o gemini
GEMINI_API_KEY=…
```

Carga automática:

```bash
uv add python-dotenv --dev     # opcional
uv run --env-file .env main.py
```

---

## 10 · Docker (imagen mínima reproducible)

```Dockerfile
FROM python:3.12-slim
RUN pip install --no-cache-dir uv
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --locked            # sin --dev en prod
COPY . /app
CMD ["uv", "run", "python", "-m", "mi_proyecto"]
```

---

## 11 · CI / CD (GitHub Actions)

```yaml
name: CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv python install
      - run: uv sync --locked --dev
      - run: uv run -m pytest -q
```

---

## 12 · Calidad automática (*pre-commit*)

```bash
uv add pre-commit ruff --dev
cat > .pre-commit-config.yaml <<'YAML'
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.4.0
    hooks: [ { id: ruff } ]
YAML
uv run pre-commit install
```

---

## 13 · Hoja de comandos rápidos

```
uv init
uv python install X   |  uv python pin X
uv add paquete [...] [--dev]
uv lock   |   uv sync --locked
uv run script.py
uv tool install X     |  uvx X
```

---

## 14 · Troubleshooting exprés

| Síntoma                        | Diagnóstico                                                  | Solución                                                  |
| ------------------------------ | ------------------------------------------------------------ | --------------------------------------------------------- |
| `uv: command not found`        | PATH sin incluir `~/.local/bin` o `%USERPROFILE%\.local\bin` | Añade ruta y reinicia terminal                            |
| “Rust toolchain required”      | No hay wheel precompilada                                    | Instala *rustup* **o** usa installer *stand-alone*        |
| Windows no ve `uv` tras script | PATH no persistió                                            | Ejecuta installer como **Admin** o añade ruta manualmente |

---

### 🎯 Recuerda

* **Siempre** `uv lock` + `uv sync --locked` antes de *commit*
* **Pin** la versión de Python por proyecto
* Separa deps `--dev` de producción
* Usa **uvx** para experimentar sin ensuciar
* Actualiza **uv** con `uv self update`

---
