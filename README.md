# Análisis de Datos - ConnectaTel

## Objetivo del proyecto

Este proyecto tiene como objetivo realizar un análisis estadístico exploratorio de los datos de una empresa de telecomunicaciones (ConnectaTel), con el fin de detectar patrones de uso, identificar valores atípicos (outliers), segmentar a los clientes según su comportamiento y edad, y generar recomendaciones de negocio basadas en los hallazgos.

El análisis abarca desde la carga y limpieza inicial de los datos, hasta la construcción de un perfil de usuario enriquecido y la generación de un insight ejecutivo para stakeholders.

## Datasets utilizados

El proyecto utiliza tres datasets en formato CSV:

- **`plans.csv`**: catálogo de los planes ofrecidos por la empresa (Basico, Premium).
- **`users_latam.csv`**: información de los usuarios (edad, ciudad, plan contratado, fecha de registro, fecha de baja, entre otros).
- **`usage.csv`**: registros individuales de uso (llamadas y mensajes), incluyendo duración de llamadas y longitud de mensajes.

## Etapas del análisis realizadas

1. **Carga de datos y vista rápida**: importación de librerías y carga de los tres datasets.
2. **Exploración de la estructura de los datasets**: revisión de dimensiones, tipos de datos y valores nulos con `.shape` e `.info()`.
3. **Identificación de problemas de calidad de datos**:
   - Revisión de valores nulos por columna y su proporción.
   - Detección de valores inválidos o sentinels (por ejemplo, edades negativas y ciudades con valor `'?'`).
   - Revisión y estandarización de fechas, incluyendo la detección de años fuera de rango (fechas de registro futuras imposibles).
4. **Limpieza básica de datos**: corrección de sentinels, imputación de valores faltantes (mediana para edad) y tratamiento de fechas inválidas.
5. **Summary statistics de uso por usuario**: agregación de la tabla de uso por usuario (cantidad de mensajes, llamadas y minutos totales de llamada) y combinación con el perfil de usuario.
6. **Visualización de distribuciones y detección de outliers**: histogramas y boxplots de las variables clave (edad, mensajes, llamadas, minutos de llamada), segmentados por tipo de plan, y cálculo de límites mediante el método IQR.
7. **Segmentación de clientes**:
   - Por nivel de uso (Bajo uso, Uso medio, Alto uso), según cantidad de llamadas y mensajes.
   - Por edad (Joven, Adulto, Adulto Mayor).
8. **Insight ejecutivo para stakeholders**: síntesis de los hallazgos en conclusiones accionables sobre segmentación, patrones de uso, outliers y recomendaciones de negocio.

## Cómo ejecutar el notebook

1. Abre el notebook (`.ipynb`) en [Google Colab](https://colab.research.google.com) o en tu entorno local de Jupyter.
2. Asegúrate de tener instaladas las siguientes librerías: `pandas`, `numpy`, `seaborn`, `matplotlib`.
3. Verifica que los archivos `plans.csv`, `users_latam.csv` y `usage.csv` estén disponibles en la ruta `/datasets/` (o ajusta la ruta según donde los hayas guardado).
4. Ejecuta las celdas en orden, de arriba hacia abajo, ya que cada sección depende de los pasos de limpieza y transformación previos.

## Herramientas utilizadas

- Python (pandas, numpy)
- Visualización: seaborn, matplotlib
- Jupyter Notebook / Google Colab
