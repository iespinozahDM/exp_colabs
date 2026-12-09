# Experimentos Colaborativos — Selección de Meses de Entrenamiento (Grupo B)

## Objetivo
Evaluar el impacto de distintas estrategias de selección temporal de meses de entrenamiento sobre la ganancia económica en test (`202106`), analizando el efecto de las anomalías de pandemia (`202001–202101`) y de los bordes iniciales de los *lags* históricos (`201901–201902`).

---

## Diseño Experimental y Resultados (`202106`)

En todos los experimentos los únicos parámetros que se modificaron fueron las semillas y los meses de entrenamiento, manteniendo los hiperparámetros proporcionados por el baseline de la cátedra.

### 1. Fase Exploratoria (1 semilla primigenia, 10 semillas finales)
* **Ventanas móviles recientes (`ultimos_6` a `ultimos_24`):** Se evaluaron ventanas continuas de `6, 9, 12, 15, 18, 21 y 24 meses` hacia atrás desde `202104` frente al baseline completo (`28 meses = 496,70 M`).
  * **Resultado:** Ninguna ventana reciente superó el baseline (`443,6 M` con 6m hasta `494,4 M` con 24m), por lo que fueron descartadas sin pasar a multi-semilla.
* **Enfoques exploratorios adicionales:**
  * `Estacional Q2 + 2021 (10m)`: `490,80 M` (`-5,90 M` vs. baseline).
  * `Ventana limpia sin lags iniciales (26m: 201903–202104)`: `498,16 M` (`+1,46 M` vs. baseline).

### 2. Fase Confirmatoria y Super-Ensambles (10 semillas primigenias × 10 semillas finales = 100 modelos c/u)
Al eliminar el período anómalo de baja proporción de bajas (`202001–202101`), ambas estrategias superaron al baseline y fueron evaluadas mediante **10 repeticiones independientes con Optimización Bayesiana completa** y **Test de Mann-Whitney-Wilcoxon**:

| Estrategia | Meses Entrenados | Mediana (10 reps) | Media ± SD | Super-Ensamble (100 mod) | Corte Fijo (`10k–11k`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **`Bajas_prop_normal (15m)`** | `201901–201912` + `202102–202104` | `497,43 M` | `497,63 ± 6,33 M` | **`503,60 M`** | `501,60 – 504,35 M` |
| **`Bajas_prop_sin_lags (13m)`** *(Ganador)* | `201903–201912` + `202102–202104` | `497,50 M` | `496,69 ± 6,52 M` | **`507,42 M`** | **`507,10 M`** |

* **Test de Wilcoxon (`15m` vs. `13m`):** `p-valor bilateral = 0,9705` (empate estadístico a nivel de corrida individual, pero **`13m`** logra **+3,82 M** en el Super-Ensamble y **+2,75 a +5,50 M** en corte fijo honesto utilizando solo el ~46% de los meses originales).

---

## Estructura del Repositorio
* `01_exploracion_ventanas_6a24.ipynb`: Evaluación de ventanas móviles recientes (`6, 9, 12, 15, 18, 21 y 24 meses`).
* `02_exploratorios_q2_y_26m.ipynb`: Pruebas exploratorias de estacionalidad (`Q2 + 2021`) y ventana `26m` (`201903–202104`).
* `03_churn_15m_10semillas.ipynb`: Corrida completa de `Bajas_prop_normal (15m)` con 10 semillas primigenias.
* `04_churn_13m_10semillas.ipynb`: Corrida completa de `Bajas_prop_sin_lags (13m)` con 10 semillas primigenias.
* `config_nuevo.yaml`: Archivo de configuración de hiperparámetros y estrategia de búsqueda (`mlr3mbo`).
* `resultados/`: Tablas resumen (`.csv`), gráficos comparativos (`.png`) y script de consolidación / Test de Wilcoxon.
