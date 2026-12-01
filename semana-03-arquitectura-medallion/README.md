# Semana 3 — Arquitectura Medallion: Bronze → Silver

## Descripción del proyecto

En esta etapa del Bootcamp de Ingeniería de Datos se implementó un pipeline de transformación de datos inmobiliarios utilizando **Databricks SQL, Delta Lake y la arquitectura Medallion**.

El objetivo fue transformar registros de la capa Bronze en datos estructurados y validados para su almacenamiento en Silver, aplicando reglas de limpieza, conversión de tipos, deduplicación y clasificación geográfica.

## Tecnologías utilizadas

- Databricks SQL
- Delta Lake
- Unity Catalog
- Git y GitHub
- SQL: CTEs, `TRY_CAST`, `CASE WHEN`, `ROW_NUMBER()`, `JOIN` y funciones de ventana

## Arquitectura del proyecto

**Bronze → Transformaciones SQL → Silver → Análisis y validación**

**Bronze:** `workspace.bronze.properties_bronze`

Almacena los registros originales del conjunto de datos inmobiliarios.

**Silver:** `workspace.silver.propiedades`

Contiene los registros seleccionados y preparados mediante transformaciones SQL.

**Gold:** esquema preparado para futuros modelos orientados al negocio. No se implementaron tablas Gold en esta etapa.

## Transformaciones implementadas

1. **Conversión de tipos:** utilización de `TRY_CAST` para transformar precios, superficies y otros campos.
2. **Limpieza de datos:** exclusión de registros con precios o superficies no positivos, y tratamiento de valores especiales como `antiguedad = 999`.
3. **Deduplicación:** aplicación de `ROW_NUMBER()` agrupando por precio y URL para seleccionar una fila por grupo.
4. **Clasificación geográfica:** estandarización de `partido` y `region` mediante `CASE WHEN`, `RLIKE` y `LIKE`.
5. **Variables derivadas:** cálculo de `precio_por_m2`.
6. **Metadatos:** incorporación de tabla de origen y marca temporal de procesamiento.

El pipeline se organiza mediante las vistas temporales `silver_previa`, `mapeo_geografico` y `silver_carga`.

## Resultados del procesamiento

| Indicador | Resultado |
|---|---:|
| Registros en Bronze | 1.246.131 |
| Registros en Silver | 1.062.003 |
| Registros no incorporados | 184.128 |
| Porcentaje conservado en Silver | 85,22 % |

### Auditoría de registros no incorporados

| Motivo | Registros |
|---|---:|
| No superaron los filtros de precio o superficie | 56.343 |
| Filas adicionales por la clave precio y URL | 120.076 |
| Candidatos sin partido identificado | 7.709 |
| **Total** | **184.128** |

Estas categorías corresponden a etapas consecutivas del pipeline y no se superponen.

## Validaciones de calidad

La validación previa a la carga confirmó:

- 1.062.003 registros preparados.
- 0 partidos nulos o vacíos.
- 0 precios nulos o no positivos.
- 0 superficies nulas o no positivas.

La comparación entre `silver_carga` y la tabla Silver devolvió una diferencia de **0 registros**, confirmando consistencia de volumen.

## Análisis realizados sobre Silver

Se desarrollaron consultas para:

- Calcular métricas de precios por partido, tipo de operación y moneda.
- Construir rankings mediante `ROW_NUMBER()`.
- Analizar la distribución de propiedades según la cantidad de ambientes.
- Verificar tablas y registros por capa.
- Auditar las diferencias entre Bronze y Silver.

## Limitaciones identificadas

- La clasificación de `partido` alcanzó una cobertura del 98,78 % entre los registros válidos evaluados.
- La cobertura de `region` fue del 52,34 %, por lo que el mapeo todavía requiere mejoras.
- La coincidencia de precio y URL no garantiza que dos filas sean duplicados idénticos.
- La coincidencia de cantidades entre Silver y `silver_carga` no demuestra igualdad fila por fila.
- El pipeline utiliza una carga completa con `INSERT OVERWRITE`, no una carga incremental.
- No se verificó una ejecución integral desde cero de la versión final del notebook.

Las transformaciones se implementaron directamente sobre Bronze mediante `silver_previa`, en lugar de reconstruir la cadena de vistas de limpieza propuesta en el ejercicio 3.1 de la guía.

## Recomendaciones de ejecución

Las vistas temporales deben crearse en este orden:

1. `silver_previa`
2. `mapeo_geografico`
3. `silver_carga`

Antes de ejecutar `INSERT OVERWRITE`, se debe comprobar la calidad y cantidad de los registros preparados.

**Advertencia:** `INSERT OVERWRITE` reemplaza los datos de la tabla Silver. No debe ejecutarse indiscriminadamente en un entorno que contenga información que deba conservarse.

## Archivo principal

`03_Arquitectura_Medallion.ipynb`

Notebook con las transformaciones, las consultas de análisis y las verificaciones desarrolladas durante la Semana 3.

## Próximos pasos

- Mejorar la cobertura del mapeo geográfico.
- Refinar los criterios de deduplicación.
- Implementar pruebas automatizadas de calidad de datos.
- Desarrollar la capa Gold para análisis orientados al negocio.