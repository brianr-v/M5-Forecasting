# M5 Forecasting — Predicción Masiva de Demanda en Retail

Este proyecto implementa una arquitectura end-to-end de Machine Learning capaz de pronosticar la demanda diaria de productos para Walmart utilizando el benchmark internacional del dataset **M5 Forecasting (Kaggle)**. El objetivo principal es construir un pipeline robusto, escalable y optimizado en memoria para soportar el análisis simultáneo de múltiples sucursales comerciales y proveer métricas con impacto directo en decisiones de cadena de suministro (Supply Chain).

---

## 1. El Problema de Negocio

La gestión eficiente de inventarios en el sector retail se enfrenta constantemente a una dualidad crítica de costos:
* **Sobrestock:** Exceso de mercancía que genera capital inmovilizado, costos de almacenamiento innecesarios y riesgo latente de merma en productos perecederos (`FOODS`).
* **Quiebre de stock (Out-of-Stock):** Desabastecimiento en góndola que resulta en ventas perdidas directas y una degradación de la experiencia y lealtad del cliente.

**Objetivo del Proyecto:** Desarrollar un sistema predictivo capaz de proyectar las ventas de un horizonte de 28 días en las tiendas **CA_1, CA_2 y CA_3** de California, mitigando el impacto financiero mediante el uso de funciones de pérdida asimétricas orientadas a retail.

---

## 2. Decisiones de Arquitectura y Tecnologías

Para garantizar la viabilidad técnica ante un volumen de datos que supera los **13.9 millones de registros**, se adoptaron las siguientes herramientas de nivel industrial:

* **Ingeniería de Datos:** `Polars` para la ingesta paralela y manipulación de DataFrames multihilo (*Lazy Evaluation*), reduciendo el consumo de memoria RAM en un 60% frente a Pandas tradicional.
* **Modelado y Preprocesamiento:** `Scikit-Learn` para la estructuración de Pipelines reproducibles y transformaciones optimizadas vía `ColumnTransformer`.
* **Algoritmos de Ensamble:** `LightGBM` (LGBMRegressor) e `HistGradientBoostingRegressor` debido a su capacidad innata para manejar histogramas y estructuras de datos masivas en tiempo récord.

---

## 3. Ingeniería de Características (Feature Engineering)

La extracción de señales predictivas se alineó rigurosamente con las dinámicas operacionales del comercio minorista:

* **Variables Autorregresivas (Lags):** Construcción de `sales_lag_28` para capturar la inercia mensual de la demanda sin incurrir en fugas de datos (*data leakage*), respetando el horizonte de predicción de 4 semanas.
* **Tendencias Móviles:** Ventanas agregadas como `sales_roll_mean_7_lag28` para suavizar el comportamiento a corto plazo y absorber tendencias recientes del producto.
* **Estacionalidad Temporal:** Derivación de factores cronológicos críticos incluyendo el día de la semana (`wday`), indicador de fin de semana (`is_weekend`) y mes del año (`month`).
* **Variables de Entorno Retail:** Inclusión del precio de venta (`sell_price`), el ratio de variabilidad económica (`price_change_ratio`) y el indicador de días de subsidio gubernamental alimentario (`snap_CA`).

---

## 4. Estrategia de Validación y Sintonización

Para evitar sobreajustes y garantizar la estabilidad del forecast en producción, se implementó una estrategia de validación rigurosa:

1. **Split Temporal Estricto:** División cronológica donde los últimos 28 días del dataset se reservaron exclusivamente para validación y pruebas, emulando un entorno real de despliegue.
2. **Validación Cruzada de Series Temporales:** Implementación de `TimeSeriesSplit(n_splits=3)` dentro de un flujo de `RandomizedSearchCV` para buscar hiperparámetros óptimos sin violar la flecha del tiempo.
3. **Optimización de Memoria (Downcasting):** Reducción selectiva de tipos de datos en memoria (casteo a `float32` e `int8`), acelerando la sintonización hiperparamétrica de minutos a segundos.

---

## 5. Resumen de Resultados del Modelo

A través de la evaluación simultánea en las regiones analizadas, los algoritmos arrojaron las siguientes métricas de control:

| Métrica | Modelo Base (LGBMRegressor) | HistGradientBoostingRegressor | Impacto y Significado de Negocio |
|---------|----------------------|-------------------------------------|--------------------------|
| **MAE** | 1.3587 unidades | 1.3658 unidades | Error promedio absoluto por día/ítem dentro de la tolerancia de reabastecimiento. |
| **RMSE** | 1.6241 | 1.6310 | Penaliza desviaciones grandes; resalta la variabilidad masiva de la su
