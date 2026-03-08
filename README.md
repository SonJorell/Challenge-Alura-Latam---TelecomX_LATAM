# 📊 Challenge Telecom X: Análisis de Evasión de Clientes (Churn)

Este proyecto forma parte del **Desafío Telecom X**, donde se desempeña el rol de un Analista de Datos encargado de investigar las causas detrás de la alta tasa de deserción de clientes (*Churn*) en una empresa de telecomunicaciones. El objetivo principal es limpiar, transformar y analizar los datos para proporcionar información estratégica al equipo de Ciencia de Datos.



---

## 📋 Descripción del Desafío

Telecom X ha detectado un aumento significativo en la cancelación de servicios. El proyecto se centra en aplicar habilidades de **ETL (Extract, Transform, Load)** y **EDA (Exploratory Data Analysis)** sobre un conjunto de datos en formato JSON para identificar patrones de comportamiento y factores de riesgo que influyen en la salida de los clientes.

### Objetivos Principales:
- **Extracción:** Carga de datos desde una API con estructura anidada.
- **Transformación:** Normalización de datos, tratamiento de valores nulos y corrección de tipos de datos.
- **Análisis:** Identificación de tendencias críticas (tipo de contrato, cargos mensuales, permanencia).

---

## 🛠️ Tecnologías y Herramientas

- **Lenguaje:** Python 3.10+
- **Bibliotecas Principales:**
  - `Pandas`: Manipulación y limpieza de estructuras de datos.
  - `Requests`: Consumo de datos desde la API de GitHub.
  - `Seaborn` & `Matplotlib`: Generación de visualizaciones estadísticas.
  - `Numpy`: Operaciones matemáticas y manejo de arrays.

---

## 📂 Estructura del Proyecto

### 1. Proceso de ETL (Extracción y Limpieza)
Dado que los datos originales en el archivo `TelecomX_Data.json` presentan una estructura jerárquica, se realizó un proceso de **aplanado (flattening)**. 
- **Limpieza:** Se corrigieron columnas como `Charges_Total` (de objeto a numérico).
- **Tratamiento:** Eliminación de inconsistencias en la variable objetivo `Churn`.
- **Feature Engineering:** Creación de la métrica `Cuentas_Diarias`.

### 2. Análisis Exploratorio de Datos (EDA)
Se exploraron las relaciones entre variables categóricas y numéricas:
- **Análisis por Contrato:** Identificación de la vulnerabilidad en contratos "mes a mes".
- **Análisis de Cargos:** Correlación entre el costo de los servicios y la fidelidad.
- **Visualización:** Heatmaps de correlación, Boxplots de cargos y Countplots de distribución.

---

## 📈 Hallazgos y Conclusiones

Tras el análisis, se detectaron los siguientes **insights estratégicos**:
- **Punto de Quiebre:** Los clientes con contratos mensuales tienen una tasa de fuga drásticamente superior a los contratos anuales.
- **Primeros Meses:** El riesgo de abandono es crítico durante el primer año de servicio.
- **Servicios:** Ciertos tipos de conexión a internet muestran una mayor inestabilidad en la base de clientes.

> [!TIP]
> **Recomendación:** Incentivar la migración de contratos "Month-to-month" hacia contratos de largo plazo mediante descuentos exclusivos para reducir la volatilidad.

---

## ⚙️ Cómo ejecutar el proyecto

1. **Requisitos:** Tener instalado Python y un entorno como Google Colab o Jupyter Notebook.
2. **Instalación de dependencias:**
   ```bash
   pip install pandas requests seaborn matplotlib

### 3. Ejecución ### 
Clonar este repositorio y abrir el archivo TelecomX_LATAM.ipynb. El notebook está configurado para extraer los datos automáticamente desde la URL de GitHub.

https://raw.githubusercontent.com/alura-cursos/challenge2-data-science-LATAM/refs/heads/main/TelecomX_Data.json
