# EcoBI — Dashboard Ejecutivo en la Nube

Versión web desplegable en la nube del dashboard ejecutivo **EcoBI** para el análisis y predicción de la gestión de residuos sólidos en Lima Norte. Construido con **Streamlit**, **Plotly** y **scikit-learn**.

## Características Principales

- **Filtros dinámicos:** selección por **Distrito**, **Tipo de Residuo** y **Periodo** (rango de fechas).
- **Tarjetas KPI:**
  - Total Toneladas (`t`)
  - Tiempo Prom. Ruta (`min.`)
  - Saturación Prom. (`%`)
  - Total Quejas
  - Distancia Prom. (`km`)
- **Visualizaciones interactivas (Plotly):**
  - *Total Toneladas por distrito* (gráfico de barras)
  - *Total Toneladas por residuo* (gráfico circular)
  - *Total Toneladas por fecha* (gráfico de líneas)
- **Predicciones (Regresión Lineal):**
  - *Predicción de Toneladas*
  - *Predicción de Saturación*
  - *Predicción de Quejas*
- **Tabla de detalle:** sección desplegable (*Ver registros detallados*) con los datos filtrados.

## Modelo de Datos (Copo de Nieve)

El diseño analítico del proyecto se basa en un esquema copo de nieve (*Snowflake Schema*):

![Modelo Copo de Nieve](modeloCopoNieve.png)

## Dataset

El archivo `fact_recoleccion.csv` contiene **5,000 registros** simulados con las siguientes columnas:

`RecoleccionID`, `Fecha`, `Distrito`, `Residuo`, `Toneladas`, `TiempoRuta`, `Saturacion`, `Quejas`, `DistanciaKm`, `EstadoCamion`.

## Estructura del Proyecto

```text
Proyecto_BI_Nube/
├── app.py                # Aplicación principal en Streamlit
├── fact_recoleccion.csv  # Dataset de recolección de residuos (5,000 registros)
├── modeloCopoNieve.png   # Diagrama del modelo copo de nieve
└── requirements.txt      # Dependencias del proyecto
```

## Tecnologías Utilizadas

- **Streamlit** — interfaz web interactiva
- **Pandas & NumPy** — manipulación y análisis de datos
- **Plotly** — gráficos interactivos
- **scikit-learn** — modelos predictivos con `LinearRegression`

## Instalación y Ejecución Local

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/JesusStudio/Proyecto_BI_Nube.git
   cd Proyecto_BI_Nube
   ```

2. **Crear entorno virtual e instalar dependencias**
   ```bash
   python -m venv .venv
   # Windows PowerShell
   .venv\Scripts\Activate.ps1

   pip install -r requirements.txt
   ```

3. **Ejecutar la aplicación**
   ```bash
   streamlit run app.py
   ```
   Por defecto se abrirá en `http://localhost:8501`.

## Despliegue en la Nube

Este repositorio está listo para desplegarse en **Streamlit Community Cloud**:

1. Conecta el repositorio `JesusStudio/Proyecto_BI_Nube` en Streamlit Community Cloud.
2. Selecciona la rama `main` y el archivo principal `app.py`.
3. Streamlit instalará automáticamente las dependencias definidas en `requirements.txt`.

## Repositorio

- [https://github.com/JesusStudio/Proyecto_BI_Nube](https://github.com/JesusStudio/Proyecto_BI_Nube)
