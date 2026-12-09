# Competencia02Final

## Objetivo

Código completo para preparar los datos, optimizar hiperparámetros, entrenar cinco primigenias con diez modelos derivados cada una, evaluar junio de 2021 y generar la propuesta de contactos de agosto de 2021.

El notebook contiene las salidas reales de **Competencia02** debajo de las celdas correspondientes. Sus valores numéricos se conservan. Los títulos, comentarios y explicaciones utilizan redacción neutral. La inclusión de estas salidas no requiere repetir el entrenamiento.

## Resultados incluidos

| Indicador | Resultado |
|---|---:|
| AUC de junio de 2021 | 0,930838845 |
| Ganancia histórica máxima suavizada de junio | 502.948.598,901099 |
| Ganancia puntual en el corte de junio | 500.747.500 |
| Corte histórico | 12.751 contactos |
| Clientes puntuados de agosto | 164.647 |
| Contactos propuestos para agosto | 12.751 |

Se incluyen curva ROC, comparación de AUC, curva de ganancia, matrices de confusión, correlaciones entre primigenias y distribución de puntajes de agosto. Las métricas supervisadas corresponden a junio. La evaluación real de agosto requiere las observaciones posteriores.

## Archivos

- `Competencia02Final.ipynb`: código completo, explicaciones y salidas guardadas.
- `requirements_R.txt`: versiones de referencia de R y sus bibliotecas.
- `README.md`: descripción y condiciones de reproducción.

## Dataset

El archivo `competencia_02_crudo.csv` está disponible por separado y debe conservar las 154 columnas originales y observaciones de 201901 a 202108.

```text
proyecto/
    Competencia02Final.ipynb
    README.md
    requirements_R.txt
    datasets/
        competencia_02_crudo.csv
```

También se admite el dataset junto al notebook. Para otra ubicación, completar `RUTA_DATASET` en la primera celda. Si el directorio de trabajo es distinto, completar `RAIZ_PROYECTO`. La reproducción desde cero genera sus propios archivos; no requiere modelos ni configuraciones de otros experimentos.

## Requisitos y ejecución

Utilizar R y las bibliotecas de `requirements_R.txt`. Una instalación general desde CRAN se realiza con:

```r
install.packages(c(
  "data.table", "jsonlite", "digest", "lightgbm", "openssl", "processx",
  "ps", "primes", "bbotk", "mlr3", "mlr3mbo", "mlr3learners",
  "paradox", "DiceKriging", "IRkernel", "IRdisplay"
), repos = "https://cran.r-project.org")
IRkernel::installspec()
```

La instalación obtiene las versiones disponibles en CRAN; las versiones de referencia figuran en `requirements_R.txt`. Jupyter debe estar disponible para registrar el kernel R. Consultar la [instalación de LightGBM para R](https://lightgbm.readthedocs.io/en/latest/R/index.html#installing-the-cran-package) y la [instalación de IRkernel](https://irkernel.github.io/installation/).

Para consultar los resultados guardados, abrir el notebook. Para una nueva reproducción:

1. Colocar el dataset en la ruta indicada.
2. Abrir el notebook en VSC y seleccionar el kernel R.
3. Seleccionar las corridas en `CORRIDAS`; el valor predeterminado es `1:5`.
4. Ejecutar las celdas en orden y guardar al finalizar.

La ejecución completa incluye 60 evaluaciones de búsqueda y 50 entrenamientos finales. Los resultados nuevos se guardan en `Resultados_Competencia02Final/`. La interrupción de una celda cierra sus procesos supervisados. Los checkpoints completos permiten reanudar; un ajuste detenido entre árboles debe reiniciarse.

## Método

- Entrenamiento de 201901 a 202104, con mayo excluido. Los meses posteriores se utilizan cuando corresponden a la historia de atributos o al seguimiento de etiquetas.
- Calidad mensual: una columna numérica totalmente en cero y sin NA pasa a NA en ese mes.
- Ingeniería original: 762 atributos, lag por observación previa y deltas `actual-lag1` y `actual-lag2`.
- Pesos por registro: 1 antes de octubre de 2020; luego 0,90; 0,55; 0,433333; 0,375; 0,34; 0,316667; 0,30 hasta abril de 2021.
- Primigenias: 700001, 700027, 700057, 700081 y 700099.
- Validación interna estratificada 70/30 y undersampling 0,1 de CONTINUA en el entrenamiento.
- Optimización original con mlr3mbo: 12 configuraciones iniciales y cero evaluaciones adaptativas adicionales por primigenia. Selección por AUC interno.
- Producción con todos los meses de entrenamiento, todas las bajas y una muestra de CONTINUA al 10%; diez modelos por primigenia.
- Promedio de cinco E10, con peso 20% por primigenia y 2% por modelo final.
- CPU, máximo de tres procesos de cuatro hilos según la RAM disponible, max_bin 31 y configuración estadística original.

## Evaluación y selección

ROC y AUC utilizan BAJA+1 o BAJA+2. La ganancia económica utiliza BAJA+2: +1.072.500 por acierto contactado y -27.500 para los demás contactos. El corte se determina por el máximo de la media móvil centrada de 1.001 posiciones sobre todo el ranking de junio.

La misma cantidad de contactos se aplica al ranking de agosto. La ganancia de junio no garantiza la ganancia de agosto. Los puntajes sin calibrar no deben sumarse para estimar un número de bajas.

## Salidas de una reproducción

Dentro de `Resultados_Competencia02Final/` se generan:

- `propuestas/clientes_seleccionados_202108.csv`: identificadores seleccionados.
- `propuestas/clientes_seleccionados_202108_detalle.csv`: posiciones y puntajes.
- `propuestas/Competencia02_202108.csv`: todos los clientes con `numero_de_cliente,Predicted`; 1 significa contactar.
- `predicciones/ranking_completo_202108.csv`: ranking completo.
- `tablas/`, `graficos/` y `resumen_Competencia02Final.json`: indicadores y resultados.
- `semilla_<primigenia>/`: modelos, búsqueda, predicciones, importancia y checkpoints.

El código y la lógica fueron comprobados con pruebas pequeñas y una función simulada; las salidas guardadas provienen de la corrida real de Competencia02. No se ejecutó un nuevo entrenamiento de Competencia02Final para incorporar esas salidas.
