# Proyecto EDA con Python: campañas de marketing bancario

Análisis exploratorio de datos (EDA) de las campañas de marketing telefónico de una institución bancaria portuguesa, cuyo objetivo era que los clientes contratasen un depósito a plazo. Proyecto del módulo **Python for Data**.

## Estructura del repositorio

```
datos/
    raw/          bank-additional.csv, customer-details.xlsx (datos originales)
    processed/    bank_limpio.csv, clientes_limpio.csv, datos_unidos.csv

notebooks/
    eda_banco.ipynb  código en notebook, con resultados y gráficos
graficos/         11 gráficos generados (PNG)
```

## Cómo ejecutarlo

```
pip install pandas matplotlib seaborn openpyxl
python datos/eda_banco.ipynb
```

El script debe lanzarse desde la carpeta principal del repositorio. El notebook `notebooks/eda_banco.ipynb` se abre con Jupyter (por ejemplo, desde Anaconda) y se ejecuta celda a celda.

## Pasos seguidos

1. **Carga y exploración**: lectura del CSV y de las 3 hojas del Excel; revisión de dimensiones, tipos, nulos y duplicados.
2. **Limpieza de `bank-additional.csv`**:
   - Eliminación de la columna `Unnamed: 0` (índice antiguo) y cambio de `.` por `_` en los nombres de columna.
   - Conversión a número de `cons.price.idx`, `cons.conf.idx`, `euribor3m` y `nr.employed` (venían como texto con coma decimal).
   - Paso a minúsculas de `marital` y `poutcome`.
   - Conversión de `date` ("2-agosto-2019") a fecha y creación de `contact_month` y `contact_year`.
   - Nulos: `age` → mediana; `job`, `marital`, `education` → "unknown"; `cons_price_idx` y `euribor3m` → mediana de su periodo (`groupby` por `cons_conf_idx`); `default`, `housing`, `loan` y `date` se dejan vacíos para no inventar datos.
   - Nuevas columnas: `y_num`, `contactado_antes`, `grupo_edad`, `duracion_min`.
3. **Limpieza de `customer-details.xlsx`**: unión de las 3 hojas añadiendo `anio_alta`, renombrado de columnas y nuevas columnas `total_hijos` y `tramo_ingresos`.
4. **Unión** de ambos conjuntos por `id_` (43.000 filas, 37 columnas) y guardado en `datos/processed/`.
5. **Análisis descriptivo**: estadísticos, distribuciones, tasa de conversión por grupos y correlaciones.
6. **Visualización**: 11 gráficos con Matplotlib y Seaborn.

## Principales hallazgos

- Solo el **11,27 %** de los clientes contrata el depósito.
- El historial pesa mucho: quien tuvo éxito en la campaña anterior vuelve a contratar en el **65,32 %** de los casos (8,82 % sin campaña previa).
- El **móvil** convierte casi el triple que el fijo (14,74 % frente a 5,16 %).
- **Insistir no funciona**: con 1 llamada la tasa es 13,02 %; con 6 o más, 5,53 %.
- Las llamadas con contratación duran más (9,19 frente a 3,67 minutos de media; correlación 0,41), aunque la duración refleja interés y solo se conoce al acabar la llamada.
- **Estudiantes** (31,34 %), **jubilados** (25,20 %) y mayores de 65 años (46,27 %) son los que más contratan; blue-collar (6,89 %) el que menos.
- Con **euríbor** y número de empleados altos se contrata menos (correlaciones -0,31 y -0,36).
- Ingresos, número de hijos, visitas web, mes y año de contacto apenas influyen.

**Recomendación**: priorizar clientes con historial positivo, contactar por móvil, no superar 2-3 llamadas por cliente y reforzar la campaña en estudiantes y jubilados.
