# Monitor de Precios | Canasta Básica RD 2026

Análisis de precios de productos de primera necesidad en la República Dominicana, utilizando datos oficiales publicados por **Pro Consumidor** (Instituto Nacional de Protección de los Derechos del Consumidor).

---

## Objetivo

Identificar patrones de precios en distintos tipos de establecimientos (supermercados, mercados, colmados y almacenes) durante el primer trimestre de 2026, y detectar variaciones significativas entre meses.

---

## Fuente de datos

- **Institución:** Pro Consumidor — República Dominicana
- **Dataset:** Precios de Productos de Primera Necesidad 2026
- **URL:** https://www.proconsumidor.gob.do
- **Período:** Enero – Marzo 2026
- **Registros analizados:** 501 productos en 5 tipos de establecimientos

---

## Herramientas utilizadas

| Herramienta | Uso |
|---|---|
| Python (pandas) | Limpieza y transformación de datos |
| Python (matplotlib) | Visualizaciones exploratorias |
| Power BI | Dashboard interactivo final |
| Google Colab | Entorno de desarrollo |

---

## Proceso

### 1. Limpieza de datos
El dataset original presentaba los siguientes problemas que fueron corregidos:
- 340 filas vacías al final del archivo
- 4 columnas sin nombre con valores nulos
- Columna `Precio` en formato texto con comas como separadores de miles
- Años incorrectos en algunos registros (2027 y 2028 → corregidos a 2026)
- Espacios extra en nombres de productos y establecimientos

### 2. Análisis exploratorio
- Precio promedio por tipo de establecimiento
- Top 10 productos con mayor variación de precio (enero → marzo)
- Productos más caros vs más baratos del dataset

### 3. Detección de outlier
Durante el análisis se identificó una variación aparente del **692%** en el Pan Sobao. Al investigar, se determinó que no representa un aumento real de precio sino una diferencia en presentación y tipo de establecimiento:

| | Enero | Marzo |
|---|---|---|
| Precio | RD$ 7.64 | RD$ 60.51 |
| Establecimiento | Colmados | Supermercados pequeños |
| Presentación | Unidad | Funda × 10 unidades |

> Precio unitario en marzo: RD$ 6.05 — más barato que enero.

### 4. Dashboard interactivo en Power BI
Dashboard con KPIs, gráficas interactivas y filtros por mes y establecimiento.

---

## Hallazgos principales

1. **Los mercados y colmados son hasta 4 veces más baratos** que los supermercados grandes (RD$73 vs RD$283 promedio).

2. **El Aceite Crisol (+73%), Ají Cubanela Verde (+73%) y Leche en Polvo Milex (+72%)** registraron los mayores aumentos reales de precio entre enero y marzo 2026.

3. **Las leches en polvo dominan los precios más altos**, con promedios entre RD$772 y RD$1,937, reflejando su peso en el presupuesto familiar dominicano.

4. **Las frutas y viandas de mercado** (guineos, plátanos, tayota) se mantienen como los productos más accesibles, por debajo de RD$26.

---

## Estructura del repositorio

```
  monitor-precios-rd-2026
 ┣ 📓 analisis_precios_proconsumidor.ipynb   # Notebook principal
 ┣ 📊 precios_proconsumidor_limpio.csv       # Dataset limpio
 ┣ 🖼️ grafica1_establecimientos.png          # Precio promedio por establecimiento
 ┣ 🖼️ grafica2_subidas.png                   # Top 10 productos con mayor aumento
 ┣ 🖼️ grafica3_caros_baratos.png             # Extremos de precios
 ┗ 📄 README.md
```

---

## Vista del dashboard

### Dashboard completo
![Dashboard completo](dashboard_completo.png)

### Filtro por mes — Enero
![Filtro enero](filtro_enero.png)

### Filtro por establecimiento
![Filtro establecimiento](filtro_establecimiento.png)

---

## Autora

**Geordeline Cherlyn Dominguez Cruz**  
Estudiante de Analítica y Ciencia de los Datos — ITLA  
📧 dominguezgc06@gmail.com  
🔗 [LinkedIn](#) *(www.linkedin.com/in/geordeline-dominguez-baa083384)*
