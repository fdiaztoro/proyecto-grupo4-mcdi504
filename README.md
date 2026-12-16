# Proyecto grupo 4 · MCDI504 Machine Learning I

Proyecto ABP del curso MCDI504 Machine Learning I (Magíster en Ciencia de Datos e Inteligencia Artificial, UNAB): desde la definición analítica del problema hasta el modelamiento, en Jupyter Notebook y siguiendo la metodología KDD.

## Integrantes
- Felipe Díaz Toro ([@fdiaztoro](https://github.com/fdiaztoro))
- Pablo Ríos Passteni ([@pablo9876](https://github.com/pablo9876))
- Guillermo Subiabre Chacón ([@Gsubiabre](https://github.com/Gsubiabre))
- Ninoska Yévenes Hernández ([@nyevenes](https://github.com/nyevenes))

## Evaluaciones

| Evaluación | Pondera | Vence |
| --- | --- | --- |
| Sumativa 1 · Fase 1: definición y orientación de la situación (PDF + notebook + repositorio) | 33 % | [por completar] |
| Sumativa 2 | [por completar] | [por completar] |
| Sumativa 3 | [por completar] | [por completar] |

## Estructura
- `notebooks/`: notebooks de Jupyter (un archivo por sumativa).
- `data/raw/`: datasets de trabajo. No se suben a GitHub (ver `.gitignore`).
- `docs/`: apuntes, rúbricas y borradores de informes.
  - `docs/informe_sumativoX/`: informe PDF de cada sumativa y sus archivos de edición. En la Sumativa 1, el notebook genera las carpetas `figuras/` y `tablas/` que usa el informe. El informe se escribe en `informe.tex` y de ahí se genera el PDF del entregable, con el nombre definitivo (p. ej. `MCDI504_S1_1_GRUPO4.pdf`), igual que en los repositorios de MCDI501 y MCDI503:

    ```bash
    cd docs/informe_sumativo1
    xelatex informe.tex && xelatex informe.tex   # dos pasadas: la segunda arma el índice
    cp informe.pdf MCDI504_S1_1_GRUPO4.pdf
    ```

    Requiere XeLaTeX (BasicTeX o MacTeX) y la fuente Arial instalada; si no está, el documento usa TeX Gyre Heros como respaldo. XeLaTeX incrusta las fuentes en el PDF, que es lo que exige el formato institucional.

## Dataset
El grupo trabaja con la Encuesta Nacional de Salud (ENS) 2016-2017 del Ministerio de Salud de Chile, archivo `ENS_2016_2017_Mortalidad_hasta_2023.csv` (6.233 registros y 1.175 columnas). La variable objetivo de la clasificación es `HTA` (sospecha de hipertensión arterial).

El archivo **no se versiona**: contiene datos de salud a nivel individual, por lo que `data/raw/` está excluido en `.gitignore` y no se publica en GitHub. En las entregas se adjunta como anexo, junto al informe y al notebook.

Para trabajar en el proyecto hay que copiarlo a mano en `data/raw/`. Cada integrante lo obtiene de la carpeta compartida del grupo; la fuente original es la publicación oficial de la encuesta ([Departamento de Epidemiología, MINSAL](https://epi.minsal.cl/encuesta-ens/)).

Para verificar que todos usan la misma versión:

- Tamaño: 13.213.641 bytes
- SHA-256: `6dfe3d74db9af2c283cefaccf42749a412c1139a57de0230ea8402fb5508f236`

El notebook comprueba esta huella y las dimensiones del archivo al cargarlo (sección 4.2).

## Reglas de entrega
- Nombre del informe: `MCDI504_S1_1_GRUPO4.pdf` (sin tildes, ñ ni símbolos, máximo 20 caracteres). Notebook: `F1_Definicion.ipynb`.
- Informe en PDF con el formato institucional, tamaño carta, Arial o Calibri 11 y APA 7. El notebook se entrega ejecutado.
- Un integrante sube los archivos al buzón de Canvas con la opción "Examinar mi equipo".

## Trabajo en equipo
- `main` contiene solo lo entregado; `develop` integra el trabajo en curso.
- Cada integrante trabaja en una rama propia, abre un PR a `develop` y otra persona lo aprueba antes de fusionarlo.
- Cada notebook debe ejecutarse completo desde cero, sin errores, antes de abrir el PR.

## Requisitos y ejecución

Python 3.13 o superior. macOS trae Python 3.9, que no sirve: instalar 3.13 con `brew install python@3.13` o desde [python.org](https://www.python.org/downloads/).

### macOS y Linux (Terminal)

```bash
# 1. Clonar repositorio e ingresar a la carpeta
git clone https://github.com/fdiaztoro/proyecto-grupo4-mcdi504.git
cd proyecto-grupo4-mcdi504

# 2. Crear y activar entorno virtual
python3.13 -m venv .venv
source .venv/bin/activate

# 3. Instalar dependencias del proyecto
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

# 4. Copiar el dataset (data/raw/ no se versiona)
cp /ruta/a/ENS_2016_2017_Mortalidad_hasta_2023.csv data/raw/

# 5. Activar la higiene automática de notebooks en el repositorio local
# nbstripout borra las salidas (outputs) de las celdas antes de cada commit.
# --attributes .gitattributes es obligatorio: sin él, nbstripout crea .git/info/attributes,
# que tiene prioridad sobre .gitattributes y borraría las salidas de los notebooks de entrega.
nbstripout --install --attributes .gitattributes
# - extrakeys: quita metadata ruidosa que varía según el entorno de cada integrante.
# - --keep-id: evita diffs de metadata cuando alguien commitea el notebook.
git config filter.nbstripout.extrakeys "metadata.language_info.version metadata.colab cell.metadata.id cell.metadata.colab cell.metadata.outputId" \
  && git config filter.nbstripout.clean "$(git config filter.nbstripout.clean) --keep-id"

# 6. Registrar el kernel del proyecto en Jupyter
python -m ipykernel install --user --name grupo4_mcdi504 --display-name "Python (grupo4-mcdi504)"
```

### Windows (PowerShell)

```powershell
# 1. Clonar repositorio e ingresar a la carpeta
git clone https://github.com/fdiaztoro/proyecto-grupo4-mcdi504.git
cd proyecto-grupo4-mcdi504

# 2. Crear y activar entorno virtual
# Usar el lanzador "py": en Windows, "python3" suele abrir la Microsoft Store.
py -3.13 -m venv .venv
.venv\Scripts\Activate.ps1
# Si PowerShell bloquea la activación ("execution policy"), ejecutar una vez y repetir la línea anterior:
#   Set-ExecutionPolicy -Scope CurrentUser RemoteSigned

# 3. Instalar dependencias del proyecto
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

# 4. Copiar el dataset (data/raw/ no se versiona)
Copy-Item "C:\ruta\a\ENS_2016_2017_Mortalidad_hasta_2023.csv" data\raw\

# 6. Registrar el kernel del proyecto en Jupyter
python -m ipykernel install --user --name grupo4_mcdi504 --display-name "Python (grupo4-mcdi504)"
```

El paso 5 se ejecuta en **Git Bash** (no en PowerShell, que altera las comillas de `git config`), desde la carpeta del proyecto:

```bash
source .venv/Scripts/activate
nbstripout --install --attributes .gitattributes
git config filter.nbstripout.extrakeys "metadata.language_info.version metadata.colab cell.metadata.id cell.metadata.colab cell.metadata.outputId" \
  && git config filter.nbstripout.clean "$(git config filter.nbstripout.clean) --keep-id"
```

### Abrir el notebook

- En VS Code o Jupyter, elegir el kernel **"Python (grupo4-mcdi504)"** o el entorno `.venv`. **No usar** el kernel `python3` ni `base` de Anaconda: tienen otras versiones de las librerías.
- Para confirmarlo, la primera celda de código debe mostrar `numpy 2.5.3` y `pandas 3.0.5`.
- No borrar `.venv`: git usa ese Python para el filtro nbstripout, y sin él fallan los commits de notebooks.

Los notebooks de entrega conservan sus salidas (están excluidos del filtro en `.gitattributes`), porque Canvas exige el notebook ejecutado.
