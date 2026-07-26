# sprint7-final-proyect
# Análisis de Datos de Uso y Clientes — ConnectaTel

## 🎯 Objetivo del proyecto

Este proyecto tiene como fin analizar el comportamiento de uso y las características demográficas de los clientes de ConnectaTel, a partir de dos fuentes de datos: información de usuarios (`users`) y registros de actividad (`usage`).

El análisis busca:
- Diagnosticar y corregir problemas de calidad de datos (valores nulos, sentinels, fechas inválidas).
- Construir un perfil de uso por usuario (mensajes, llamadas, minutos totales).
- Segmentar a los clientes por edad y nivel de uso.
- Traducir los hallazgos en un insight ejecutivo con recomendaciones accionables para el negocio, enfocado en oportunidades de segmentación y mejora de la oferta de planes.

## 📂 Datasets utilizados

| Dataset | Descripción | Filas | Columnas principales |
|---|---|---|---|
| `users` | Información de los usuarios registrados | 4000 | `user_id`, `first_name`, `last_name`, `age`, `city`, `reg_date`, `plan`, `churn_date` |
| `usage` | Registros de actividad (mensajes y llamadas) | 40000 | `id`, `user_id`, `type`, `date`, `duration`, `length` |
| `plans` | Catálogo de planes disponibles y sus condiciones (mensajes/GB/minutos incluidos, tarifas) | 2 | `plan_name`, `messages_included`, `gb_per_month`, `minutes_included`, `usd_monthly_pay`, `usd_per_gb`, `usd_per_message`, `usd_per_minute` |

> Nota: los datasets `users` y `usage` contienen valores nulos y valores inválidos (sentinels) intencionalmente, como parte del ejercicio de limpieza de datos. El dataset `plans` se cargó como referencia de las condiciones comerciales de cada plan (Básico/Premium), pero al tener solo 2 filas (una por plan), no se utilizó de forma extensiva en el análisis más allá de dar contexto a la columna `plan` de `users`.

## 🧭 Etapas del análisis

1. **Exploración inicial**
   - Inspección de estructura (`.info()`) y tipos de dato de ambas tablas.
   - Conteo y proporción de valores nulos por columna (`.isna().sum()` / `.isna().mean()`).

2. **Detección de valores inválidos y sentinels**
   - Identificación de `-999` como sentinel en `age`.
   - Identificación de `"?"` como sentinel en `city`.
   - Revisión de fechas fuera de rango (fechas futuras) en `reg_date`.

3. **Limpieza de datos**
   - Reemplazo de `-999` por la mediana de `age`.
   - Reemplazo de `"?"` por valores nulos (`pd.NA`) en `city`.
   - Conversión de `reg_date` y `date` a formato `datetime` (`pd.to_datetime`).
   - Verificación y marcado de fechas imposibles como `pd.NaT`.

4. **Análisis de valores faltantes (MAR)**
   - Verificación de que los nulos en `duration` y `length` dependen de la columna `type` (Missing At Random), confirmando que se dejan como nulos por ser una ausencia estructural, no un error.

5. **Construcción del perfil de usuario**
   - Agregación de `usage` por `user_id`: cantidad de mensajes, cantidad de llamadas y minutos totales de llamada.
   - Combinación (`merge`) con la tabla `users` para obtener un dataset unificado (`user_profile`).

6. **Estadística descriptiva y visualización de distribuciones**
   - Resumen estadístico de variables numéricas (`age`, `cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`).
   - Distribución porcentual de la variable categórica `plan`.
   - Histogramas por variable, segmentados por tipo de plan.

7. **Identificación de outliers**
   - Boxplots para las variables clave.
   - Cálculo de límites con el método IQR y decisión de mantener o tratar los valores extremos.

8. **Segmentación de clientes**
   - Creación de `grupo_uso` (Bajo uso / Uso medio / Alto uso) según llamadas y mensajes.
   - Creación de `grupo_edad` (Joven / Adulto / Adulto Mayor) según `age`.
   - Visualización de la distribución de usuarios en cada segmento.

9. **Insight ejecutivo**
   - Síntesis de hallazgos y recomendaciones de negocio para stakeholders.

## ▶️ Cómo ejecutar el notebook

### Opción 1: Google Colab (recomendado, sin instalación)

1. Sube el archivo `.ipynb` a tu Google Drive, o ábrelo directamente desde GitHub:
   - Ve a [Google Colab](https://colab.research.google.com/).
   - Selecciona **Archivo > Abrir notebook > GitHub**.
   - Pega la URL de este repositorio y selecciona el archivo `.ipynb`.
2. Sube los datasets (`users_latam.csv`, `usage.csv` y `plans.csv`) a la sesión de Colab, o móntalos desde tu Google Drive.
3. Ejecuta las celdas en orden (`Entorno de ejecución > Ejecutar todas`).

### Opción 2: Entorno local (Jupyter Notebook)

1. Clona este repositorio:
   ```bash
   git clone <URL-del-repositorio>
   cd <nombre-del-repositorio>
   ```
2. Crea un entorno virtual e instala las dependencias:
   ```bash
   python -m venv venv
   source venv/bin/activate   # En Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Inicia Jupyter Notebook o JupyterLab:
   ```bash
   jupyter notebook
   ```
4. Abre el archivo `.ipynb` y ejecuta las celdas en orden.

## 🔁 Guía de reproducción

Para reproducir el análisis completo desde cero:

1. Asegúrate de tener los archivos de datos (`users_latam.csv`, `usage.csv`, `plans.csv`) en la misma carpeta que el notebook, o ajusta las rutas de carga (`pd.read_csv(...)`) según su ubicación.
2. Ejecuta las celdas en el orden en que aparecen en el notebook — varios pasos dependen de transformaciones hechas en celdas anteriores (por ejemplo, la limpieza de `age` y `city` debe correr antes de construir `user_profile`).
3. Verifica los conteos de nulos después de cada paso de limpieza (`.isna().sum()`) para confirmar que las correcciones se aplicaron como se espera.
4. Las visualizaciones (histogramas, boxplots, countplots) requieren `matplotlib` y `seaborn` instalados; si usas Colab, ya vienen preinstalados por defecto.

## 🛠️ Librerías utilizadas

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`

## 📌 Notas finales

Este proyecto fue desarrollado con fines educativos para practicar limpieza de datos, análisis exploratorio (EDA) y segmentación de clientes con `pandas`. Los datasets son simulados y no representan datos reales de usuarios.
