# pc1-ml-diplomatura

Solución de la **Práctica Calificada 1** del curso *Machine Learning para CCSS y Gestión Pública* (Diplomatura 2026).

## Contenido

| Archivo | Descripción |
|---|---|
| `PC1_Diplomatura_2026_solucion.ipynb` | Notebook con la solución: 1. Descenso de Gradiente; 2. Preprocesamiento y análisis exploratorio; 3. Modelos de clasificación y regresión |
| `empleo_informalidad_peru.csv` | Base de datos para los ejercicios 2 y 3 |
| `requirements.txt` | Librerías necesarias para ejecutar el notebook |

## Librerías utilizadas

Versión de Python: **3.12**

| Librería | Versión | Uso en el notebook |
|---|---|---|
| [NumPy](https://numpy.org/) | 2.5.5 | Cálculo numérico: función $f(x, y)$, gradiente, regla de actualización del descenso de gradiente, malla para el gráfico de contorno (`np.meshgrid`), distancias (`np.linalg.norm`) y valores propios de la Hessiana (`np.linalg.eigvalsh`) |
| [pandas](https://pandas.pydata.org/) | 3.1.2 | Tablas comparativas de las trayectorias y de los resultados para cada tasa de aprendizaje (`DataFrame`) |
| [Matplotlib](https://matplotlib.org/) | 3.11.2 | Gráficos de contorno (`contour`), trayectorias con flechas (`quiver`) y curva de convergencia en escala logarítmica (`semilogy`) |
| [scikit-learn](https://scikit-learn.org/) | 1.9.1 | Punto 3: división entrenamiento/prueba (`train_test_split`), `LogisticRegression`, `LinearRegression` y métricas (`accuracy_score`, `precision_score`, `recall_score`, `f1_score`, `classification_report`, `confusion_matrix`, `mean_squared_error`, `r2_score`) |
| [ipykernel](https://ipython.readthedocs.io/) | 7.4.0 | Kernel de Python que permite ejecutar las celdas del notebook en VS Code o Jupyter |

## Cómo crear el entorno

Desde la carpeta del proyecto, en **Windows (PowerShell)**:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

En **macOS / Linux**:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

> Si PowerShell no permite ejecutar `Activate.ps1`, se puede instalar sin activar el entorno:
> `.\.venv\Scripts\python.exe -m pip install -r requirements.txt`

**Alternativa con conda (Anaconda / Miniconda):**

```bash
conda create -n pc1-ml python=3.12
conda activate pc1-ml
pip install -r requirements.txt
```

## Cómo ejecutar el notebook

- **VS Code:** abrir `PC1_Diplomatura_2026_solucion.ipynb` → *Select Kernel* (esquina superior derecha) → *Python Environments* → `.venv (Python 3.12)` → *Run All*.
- **Jupyter en el navegador:** con el entorno activado, instalar `notebook` (`python -m pip install notebook`) y ejecutar `jupyter notebook`.
