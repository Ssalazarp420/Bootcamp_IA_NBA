# Bootcamp IA NBA

Proyecto de análisis y Machine Learning aplicado a datos históricos de partidos de la NBA.

## Integrantes

- Benjamin Arias Fuentes
- Eder Perez
- Sebastian Salazar Perez

## Descripción

El proyecto analiza estadísticas de partidos de la NBA y utiliza modelos de aprendizaje automático para estimar si el equipo local gana o pierde. La variable objetivo principal es `HOME_TEAM_WINS`.

El flujo de trabajo incluye:

1. Carga y exploración de datos.
2. Limpieza y preparación de variables.
3. División de datos en entrenamiento y prueba.
4. Entrenamiento y evaluación de modelos.
5. Serialización del modelo para su uso posterior.
6. Propuesta de despliegue mediante Flask.

## Estructura

```text
Bootcamp_IA_NBA/
├── IA/
│   ├── PY/
│   │   ├── app.py
│   │   └── despliegue_de_resultados_modelo.py
│   ├── static/styles.css
│   ├── templates/formulario.html
│   ├── train.py
│   ├── X_train.csv
│   ├── y_train.csv
│   ├── modelo.pkl
│   └── columnas_modelo.pkl
├── Proyecto_IA_NBA.ipynb
└── .gitignore
```

## Tecnologías

- Python 3
- Jupyter Notebook / Google Colab
- Pandas y NumPy
- Matplotlib y Seaborn
- Scikit-learn
- Imbalanced-learn
- Joblib
- Flask
- HTML y CSS

## Instalación

```bash
git clone https://github.com/Ssalazarp420/Bootcamp_IA_NBA.git
cd Bootcamp_IA_NBA
python -m venv .venv
```

Activar el entorno virtual:

```bash
# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate
```

Instalar dependencias:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn joblib flask requests jupyter
```

## Ejecutar el notebook

```bash
jupyter notebook Proyecto_IA_NBA.ipynb
```

Algunas celdas fueron diseñadas para Google Colab y pueden requerir actualizar las rutas de los archivos de datos.

## Ejecutar la aplicación Flask

Desde la carpeta `IA/PY`:

```bash
cd IA/PY
python app.py
```

Luego visita `http://127.0.0.1:5000` en el navegador.

Antes de ejecutar la aplicación, verifica que el modelo serializado, las columnas entrenadas y las plantillas estén ubicados en las rutas esperadas por el código.

## Datos y modelos

- `IA/X_train.csv`: variables de entrada.
- `IA/y_train.csv`: variable objetivo.
- `IA/modelo.pkl`: modelo serializado.
- `IA/columnas_modelo.pkl`: columnas utilizadas durante el entrenamiento.

## Consideraciones

- Los archivos `.pkl` deben utilizarse con versiones compatibles de Python y Scikit-learn.
- No almacenes claves de API directamente en el código. Usa variables de entorno.
- Las predicciones son experimentales y no sustituyen un análisis deportivo profesional.

## Mejoras futuras

- Añadir un archivo `requirements.txt`.
- Incorporar pruebas automatizadas para la API.
- Mejorar la validación cruzada y el seguimiento de métricas.
- Centralizar las rutas de datos y modelos.
- Crear una interfaz especializada para predicciones de partidos NBA.

## Enlaces

- [Repositorio](https://github.com/Ssalazarp420/Bootcamp_IA_NBA)
- [Notebook](https://github.com/Ssalazarp420/Bootcamp_IA_NBA/blob/main/Proyecto_IA_NBA.ipynb)
