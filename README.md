# ds4b-experienc-ia-en-data-science
Proyecto desarrollado dentro del programa intensivo **EXPERIENC-IA EN DATA SCIENCE** de DS4B (Data Science 4 Business).  
**Caso de uso:** Sistema de Forecasting para Retail Deportivo que reduce el error de predicción en un 80% frente al baseline y permite simular el impacto de descuentos en tiempo real.

🚀 **Demo en vivo:** [https://ds4b-experienc-ia-en-data-science-ptywbszrt44gt3bheujgvv.streamlit.app/](https://ds4b-experienc-ia-en-data-science-ptywbszrt44gt3bheujgvv.streamlit.app/)

---
## 📈 Resultados Clave del Modelo
El modelo final (`HistGradientBoostingRegressor`) superó significativamente al baseline naive (predecir la media histórica):
*   **R²:** 0.885 (explica el 88.5% de la variabilidad de las ventas).
*   **MAPE:** 18.8% (error porcentual absoluto medio).
*   **Mejora frente al baseline:** El modelo redujo el error de predicción en más de un 70% en comparación con predecir la media.
*   **Propósito de la estimación:** El modelo es altamente fiable para productos de nicho. Para superventas (Nike, Adidas), se recomienda usar bandas de incertidumbre más amplias o segmentar el modelo para una gestión de stock más conservadora.    

## 📌 Contexto y Propósito del Proyecto
El ecosistema del Data Science ha experimentado un cambio de paradigma impulsado por la IA Generativa. Hoy en día, el mayor valor reside en los perfiles híbridos (técnico-negocio) capaces de resolver problemas de negocio reales combinando metodologías de Ciencia de Datos y asistentes cognitivos de desarrollo.

Este repositorio documenta el ciclo de vida completo de un proyecto de analítica predictiva de extremo a extremo, aplicando la fórmula:
**Problema de Negocio ⟶ Modelo de Machine Learning ⟶ Aplicación Interactiva (App)**

## 🎯 Caso de Negocio: Retail Deportivo
*   **Problema:** Optimizar la estimación de demanda y ventas en un retailer deportivo para anticipar compras, controlar stock y diseñar estrategias comerciales eficientes.
*   **Solución de Machine Learning:** Construcción, validación y evaluación de un pipeline de Forecasting avanzado basado en Gradient Boosting (HistGradientBoostingRegressor de Scikit-Learn), elegido por su eficiencia y manejo nativo de valores nulos.
*   **Entregable de Negocio:** Aplicación web interactiva desarrollada con Streamlit que permite a los tomadores de decisiones simular escenarios comerciales modificando variables clave como descuentos, estacionalidad y festivos, con predicciones recursivas día a día.

## 🗺️ Metodología y Roadmap de Desarrollo (DS4B)
El proyecto sigue rigurosamente las etapas del programa profesional de DS4B:

*   **Etapa 1: Fundamentos y Estación de Trabajo**
    *   Configuración del entorno profesional y gestor de paquetes con Miniconda.
    *   Entorno de desarrollo guiado con IA (Google Antigravity / VS Code).
    *   Gobernanza de IA mediante directivas estructuradas (`.agent/instructions.md`).
    *   Creación y registro de kernels Jupyter para el entorno aislado `forecasting`.
*   **Etapa 2: Análisis, Preparación y Modelización**
    *   **Ingesta y Calidad de Datos:** Auditoría, depuración y consistencia de datos iniciales.
    *   **Análisis Exploratorio de Datos (EDA):** Detección de patrones temporales, correlaciones y tendencias.
    *   **Ingeniería de Características:** Generación de variables temporales, desfases (lags), festivos de España (`holidays`) y métricas de negocio (ratios de precios).
    *   **Entrenamiento y Evaluación:** Ajuste de modelos de Machine Learning (HistGradientBoostingRegressor), validación temporal (2021-2023 train, 2024 validation) y métricas de error (MAE, RMSE, MAPE, R²).
*   **Etapa 3: Implementación y Despliegue**
    *   Pipeline de procesamiento para predicción sobre nuevos datos (inferencia).
    *   Construcción y despliegue del simulador interactivo en Streamlit Community Cloud.
    *   Buenas prácticas de reproducibilidad, documentación y control de versiones.

## 🛠️ Stack Tecnológico
| Capa | Tecnologías |
| :--- | :--- |
| **Entorno & Lenguaje** | Python 3.12.8 (aislado en entorno Conda `forecasting`), Miniconda |
| **Manipulación & Cómputo** | Pandas, NumPy |
| **Machine Learning** | Scikit-Learn (HistGradientBoostingRegressor) |
| **Visualización** | Matplotlib, Seaborn |
| **Reglas de Negocio** | Holidays (Calendario oficial de festivos en España) |
| **Interfaz & Despliegue** | Streamlit, Streamlit Community Cloud |
| **Desarrollo & IA** | VS Code, Jupyter Notebooks, Directivas de Agente (`.agent/`), Continue + Abacus.AI (Claude Sonnet 5.5) |

## 📂 Estructura del Repositorio

```text
ds4b-experienc-ia-en-data-science/
├── .agent/               # Directivas de contexto, whitelist y comportamiento del agente IA
├── .vscode/              # Configuración del espacio de trabajo y kernel predeterminado
├── notebooks/            # Cuadernos de análisis exploratorio y modelado (entrenamiento.ipynb, forecasting.ipynb)
├── data/                 # Almacenamiento local estructurado (raw / processed)
├── models/               # Serialización de modelos predictivos entrenados (modelo_final.joblib)
├── app/                  # Código fuente de la aplicación interactiva de simulación (Streamlit)
├── BITÁCORA.md           # Registro exhaustivo de auditoría técnica y configuración paso a paso
├── requirements.txt      # Dependencias del proyecto para despliegue
└── README.md             # Vitrina y documentación ejecutiva del proyecto

## ⚙️ Estándares de Ingeniería y Gobernanza
*   **Aislamiento Estricto:** Entorno dedicado para evitar colisiones de dependencias globales.
*   **Gobernanza del Asistente:** Whitelist de librerías y control explícito de variables del DataFrame (`df`) para prevenir alucinaciones de código y fugas de datos (*data leakage*).
*   **Portabilidad Total:** Uso de rutas relativas con `pathlib.Path` y código reproducible.
*   **Validación Cruzada de Modelos:** Separación temporal estricta (entrenamiento con datos hasta 2023, validación con 2024) y verificación de métricas contra un *baseline* naive.

---

## 📝 Lecciones Aprendidas
*   **La importancia del contexto en IA:** El uso de directivas estrictas y asistentes como Continue + Abacus.AI (Claude Sonnet 5.5) fue crucial para evitar que la IA cometiera errores críticos, como eliminar filas con valores nulos en la fase de inferencia (donde los nulos son esperados y necesarios para el forecasting).
*   **Prevensión de Data Leakage:** La exclusión de variables colineales (como `ingresos = unidades_vendidas * precio_venta`) fue fundamental para garantizar que el modelo no hiciera "trampa" durante el entrenamiento.
*   **Del modelo a la app:** Convertir un modelo de ML en una aplicación interactiva (Streamlit) es el paso que realmente aporta valor al negocio, permitiendo simular escenarios y tomar decisiones informadas.

---
*Proyecto desarrollado por Vehiller D'windt como parte del programa EXPERIENC-IA EN DATA SCIENCE de DS4B.*