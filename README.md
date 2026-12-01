
# Bootcamp de Ingeniería de Datos

Repositorio de ejercicios y proyectos prácticos
desarrollados durante mi formación en Ingeniería
de Datos, utilizando Databricks, SQL y GitHub.

## Tecnologías

- Databricks SQL
- Unity Catalog
- Git y GitHub
- SQL avanzado: CTEs y Window Functions
- Análisis Exploratorio de Datos (EDA)
- Delta Lake y arquitectura Medallion

## Semana 2 — SQL avanzado y EDA

### 1. Práctica de SQL avanzado

Notebook: `01_CTEs_Window_Functions.ipynb`

Ejercicios de consultas SQL, CTEs, funciones
de ventana, rankings y análisis comparativos
sobre el dataset de taxis de Nueva York.

### 2. EDA de propiedades inmobiliarias

Notebook: `02_EDA_Propiedades.ipynb`

Análisis exploratorio de 1.246.131 registros
inmobiliarios almacenados en una tabla Bronze.

Se realizaron:
- Exploración inicial y revisión de tipos de datos.
- Análisis de valores nulos.
- Distribuciones de variables categóricas.
- Estadísticas descriptivas.
- Detección de posibles duplicados y outliers.
- Comparaciones mediante funciones de ventana.


## Principales hallazgos

El análisis exploratorio se realizó sobre
1.246.131 registros inmobiliarios.

### Distribución de propiedades

- Alquiler: 50,28 %.
- Venta: 48,42 %.
- Alquiler temporal: 1,17 %.

### Calidad de datos

- Orientación cardinal: 92,50 % de valores nulos.
- Antigüedad: 99,36 % de registros con valor 999,
  identificado como posible placeholder.
- Precios inválidos: 0,59 %.
- Superficies totales inválidas: 3,98 %.
- 134.227 registros adicionales en grupos
  potencialmente duplicados según precio y URL.


---

## Semana 3 — Arquitectura Medallion

### Pipeline Bronze → Silver

Implementación de un pipeline de ingeniería de
datos inmobiliarios utilizando Databricks SQL,
Delta Lake y Unity Catalog.

El objetivo fue transformar los datos originales
de Bronze en registros estructurados y validados
para su almacenamiento en Silver.

### Transformaciones realizadas

- Conversión de tipos mediante `TRY_CAST`.
- Limpieza de precios y superficies inválidas.
- Tratamiento de valores especiales, como
  `antiguedad = 999`.
- Selección de registros con `ROW_NUMBER()`.
- Estandarización geográfica de partidos y regiones.
- Cálculo de `precio_por_m2`.
- Incorporación de metadatos de procesamiento.
- Validaciones de calidad y auditoría del pipeline.

### Resultados

| Indicador | Registros |
|---|---:|
| Bronze | 1.246.131 |
| Silver | 1.062.003 |
| No incorporados | 184.128 |
| Porcentaje conservado | 85,22 % |

La validación previa a la carga confirmó
cero partidos, precios y superficies inválidos
según las reglas evaluadas.

También se comprobó que `silver_carga`
y la tabla Silver tenían la misma cantidad
de registros.

### Limitaciones

- La deduplicación por precio y URL no garantiza
  que todos los registros sean idénticos.
- La clasificación geográfica de regiones
  todavía puede mejorarse.
- La ejecución integral del notebook desde cero
  aún no ha sido verificada.

### Archivos de la Semana 3

- [Notebook de Arquitectura Medallion](semana-03-arquitectura-medallion/03_Arquitectura_Medallion.ipynb)
- [Documentación completa](semana-03-arquitectura-medallion/README.md)

