# repositorio-TI26-Hurtado
Proyecto ML + Exposición (Univalle): predicción de precios de viviendas en Melbourne con Regresión Lineal, K-Means y Multi-Armed Bandits.
# Predicción, Segmentación y Optimización de Precios de Viviendas en Melbourne (Proyecto ML - LI22)

**Estudiante:** Nayara Kate Hurtado Barja  
**Universidad:** Universidad Privada del Valle (Univalle) — Ingeniería de Sistemas Informáticos  
**Escenario Asignado (Fila N.° 1):** Predicción de precios de viviendas  
**Enfoques Implementados:**
- **Aprendizaje Supervisado:** Regresión Lineal Múltiple (estimación de precio base según superficie, ubicación, habitaciones y antigüedad).
- **Aprendizaje No Supervisado:** Clustering K-Means ($k = 3$) para segmentación estructural del inventario inmobiliario.
- **Aprendizaje por Refuerzo:** Multi-Armed Bandits (`UCB1` y `$\epsilon$-Greedy`) en entorno simulado de fijación de precios de publicación.

---

## Descripción y Fuente del Dataset

- **Dataset:** `Melbourne_housing_FULL.csv` (*Melbourne Housing Market*, publicado en Kaggle por Tony Pino).
- **Dimensiones originales:** `34.857` registros $\times$ `21` columnas (`8` variables categóricas y `13` variables numéricas).
- **Justificación:** Cumple con holgura los requisitos de LI22 ($\ge 5.000$ registros, $\ge 13$ columnas, $\ge 3$ categóricas y $\ge 10$ numéricas) e incluye las variables estructurales, espaciales y de antigüedad necesarias para entrenar los tres enfoques tras aplicar limpieza de nulos, filtrado de valores atípicos extremos (percentil 99), codificación `OneHotEncoder` y estandarización `StandardScaler`.

---

## Estructura del Repositorio

```text
repositorio-TI26-Hurtado/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/
│   │   └── Melbourne_housing_FULL.csv
│   └── processed/
│       ├── melbourne_clean.csv
│       ├── melbourne_clustered.csv
│       ├── X_train_scaled.csv
│       ├── X_test_scaled.csv
│       ├── y_train.csv
│       ├── y_test.csv
│       ├── preprocessor.joblib
│       ├── linear_regression_model.joblib
│       ├── supervised_metrics.csv
│       ├── cluster_profiles.csv
│       └── rl_bandits_results.csv
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_supervised_model.ipynb
│   ├── 04_unsupervised_model.ipynb
│   ├── 05_reinforcement_learning.ipynb
│   └── 06_model_comparison.ipynb
└── docs/
    ├── Evidencia/
    ├── informe_final.pdf
    └── presentacion.pdf

    Instrucciones Rápidas para Reproducir el EntornoClonar el repositorio:Bashgit clone [https://github.com/n4yo-k/repositorio-TI26-Hurtado.git](https://github.com/n4yo-k/repositorio-TI26-Hurtado.git)
cd repositorio-TI26-Hurtado
Crear y activar el entorno virtual:Bashpython -m venv .venv
# En Windows (Git Bash):
source .venv/Scripts/activate
Instalar dependencias:Bashpip install -r requirements.txt
Ejecutar los notebooks en orden secuencial:01_EDA.ipynb $\rightarrow$ 02_preprocessing.ipynb $\rightarrow$ 03_supervised_model.ipynb $\rightarrow$ 04_unsupervised_model.ipynb $\rightarrow$ 05_reinforcement_learning.ipynb $\rightarrow$ 06_model_comparison.ipynb.