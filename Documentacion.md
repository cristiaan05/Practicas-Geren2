# 2. Análisis Exploratorio de Ventas
| # | Nombre completo                   | Carné        |
|---|-----------------------------------|--------------|
| 1 | Marco Antonio Solís Gonzalez      | 202003220 |
| 2 | Cristian Fernando Hernández Tello | 202010905 |



## 2.a) Obtener datos

```sql
SELECT
  id_orden,
  DATE(fecha_compra)   AS fecha_compra,
  id_cliente,
  genero_cliente,
  edad_cliente,
  categoria_producto,
  nombre_producto,
  precio_producto,
  cantidad_comprada,
  total_orden,
  metodo_pago,
  region_envio
FROM ventas;
```

## 2.b) Estadísticas básicas (media, mediana, moda)
### Media (AVG)
```
SELECT 'precio_producto'   AS columna, AVG(precio_producto)   AS media FROM ventas
UNION ALL
SELECT 'cantidad_comprada', AVG(cantidad_comprada)             FROM ventas
UNION ALL
SELECT 'total_orden',       AVG(total_orden)                   FROM ventas
UNION ALL

```

![Logo de la empresa](./imagenes/2.b.png)

## Mediana
### Mediana de total_orden:

```
WITH ord AS (
  SELECT total_orden AS val,
         ROW_NUMBER() OVER (ORDER BY total_orden) AS rn,
         COUNT(*)    OVER ()                       AS cnt
  FROM ventas
  WHERE total_orden IS NOT NULL
)
SELECT AVG(val) AS mediana_total_orden
FROM ord
WHERE rn IN (FLOOR((cnt + 1)/2), CEIL((cnt + 1)/2));

```
![alt text](./imagenes/mediana.png)

## Moda (valor más frecuente)
### Moda de total_orden:
```
SELECT val AS moda_total_orden
FROM (
  SELECT total_orden AS val, COUNT(*) c
  FROM ventas
  WHERE total_orden IS NOT NULL
  GROUP BY total_orden
  ORDER BY c DESC, val ASC
  LIMIT 1
) t;

```
![alt text](./imagenes/moda.png)

## Distribución de ventas por categoría de producto.
![Logo de la empresa](./imagenes/2.a.png)

## Distribución de ventas por región.
![alt text](./imagenes/2.c.png)


## 3.a) Meses con mayores y menores ventas
```
-- Base mensual (reúsa para gráficos/validaciones)
CREATE OR REPLACE VIEW vw_tendencias_mensuales AS
SELECT
  DATE_FORMAT(o.fecha_compra, '%Y-%m') AS anio_mes,
  SUM(COALESCE(o.total_orden, o.cantidad * p.precio)) AS total_ventas,
  COUNT(*)                                            AS num_ordenes,
  SUM(o.cantidad)                                     AS unidades_vendidas,
  AVG(COALESCE(o.total_orden, o.cantidad * p.precio)) AS ticket_promedio
FROM ordenes_venta o
JOIN productos p ON p.id_producto = o.id_producto
GROUP BY anio_mes;
```
![alt text](./imagenes/3.a.png)

## 3.b) Productos más vendidos y menos populares

```
-- Acumulados por producto (incluye productos sin ventas)
CREATE OR REPLACE VIEW vw_productos_ranking AS
SELECT
  p.id_producto,
  p.nombre,
  p.categoria,
  COALESCE(SUM(o.cantidad), 0)                                       AS unidades_vendidas,
  COALESCE(SUM(COALESCE(o.total_orden, o.cantidad * p.precio)), 0.0) AS ingresos
FROM productos p
LEFT JOIN ordenes_venta o ON o.id_producto = p.id_producto
GROUP BY p.id_producto, p.nombre, p.categoria;
```
![alt text](./imagenes/3.b.png)


## 4.a) Agrupar clientes por edad y analizar patrones
### Segmentos de edad
```
CREATE OR REPLACE VIEW vw_ov_segmento_edad AS
SELECT
  *,
  CASE
    WHEN edad_cliente IS NULL THEN 'Desconocida'
    WHEN edad_cliente < 18   THEN '13-17'
    WHEN edad_cliente BETWEEN 18 AND 24 THEN '18-24'
    WHEN edad_cliente BETWEEN 25 AND 34 THEN '25-34'
    WHEN edad_cliente BETWEEN 35 AND 44 THEN '35-44'
    WHEN edad_cliente BETWEEN 45 AND 54 THEN '45-54'
    WHEN edad_cliente BETWEEN 55 AND 64 THEN '55-64'
    ELSE '65+'
  END AS segmento_edad
FROM vw_ov_base_con_cliente;
```

![alt text](./imagenes/4a.png)

## 4.b) Comparar comportamiento entre géneros
```
SELECT
  COALESCE(genero_cliente, 'N') AS genero,
  COUNT(DISTINCT id_orden)      AS num_ordenes,
  SUM(cantidad)                 AS unidades,
  SUM(total_orden)              AS ventas,
  AVG(total_orden)              AS ticket_promedio
FROM vw_ov_base_con_cliente
GROUP BY genero
ORDER BY ventas DESC;
```

![alt text](./imagenes/4b.png)

### Top categorías por género

![alt text](./imagenes/4b2.png)