# Tarea 14. Los datos por dentro

**Módulo:** Sistemas de Xestión Empresarial (SXE) — CFGS DAM 2

**Curso:** 2026–2027

## Ejercicio 1. Copia y restauración

### Procedimiento realizado

1. Se realizó una copia completa de la base de datos `demo` desde el gestor de bases de datos de Odoo (`http://localhost:8069/web/database/manager`) en formato `.zip (includes filestore)` para conservar tanto el volcado SQL como la carpeta `filestore/`.

2. Se restauró la copia bajo el nombre `demo_rest`, indicando que se trataba de una copia.

3. Se verificó la integridad de la restauración comparando el recuento de registros en ambas bases mediante `sql/00_recuento.sql`.

### Sentencia de comprobación (`sql/00_recuento.sql`)

```sql
SELECT 'contactos' AS que, count(*) FROM res_partner
UNION ALL SELECT 'facturas', count(*) FROM account_move WHERE move_type <> 'entry'
UNION ALL SELECT 'adjuntos', count(*) FROM ir_attachment;
```

### Capturas

* **Gestor de bases de datos de Odoo (`demo` y `demo_rest`):**

  ![Gestor de bases de datos](capturas/ej1_gestor_bd.png)

* **Recuento en `demo`:**

  ![Recuento en demo](capturas/ej1_recuento_demo.png)

* **Recuento en `demo_rest` (`contactos`: 50, `facturas`: 33, `adjuntos`: 956):**

  ![Recuento en demo_rest 1](capturas/1.png)

  ![Recuento en demo_rest 2](capturas/2.png)

## Ejercicio 2. Modelo, consultas y vista (sobre `demo`)

### Consulta C1 (`sql/C1.sql`) — Personas de contacto, empresa y país

```sql
SELECT
    p.id AS contacto_id,
    p.name AS persona_contacto,
    e.name AS empresa,
    COALESCE(c.name->>'es_ES', c.name->>'en_US') AS pais_empresa
FROM res_partner p
JOIN res_partner e ON p.parent_id = e.id
LEFT JOIN res_country c ON e.country_id = c.id
WHERE COALESCE(p.is_company, false) = false
ORDER BY e.name, p.name;
```

![Resultado C1](capturas/3.png)

### Consulta C2 (`sql/C2.sql`) — Clientes con más de dos facturas de venta confirmadas

```sql
SELECT
    rp.id AS cliente_id,
    rp.name AS cliente,
    COUNT(*) AS num_facturas,
    SUM(am.amount_untaxed) AS total_sin_iva,
    SUM(am.amount_total) AS total_con_iva,
    (CURRENT_DATE - MAX(am.invoice_date)::date) AS dias_desde_ultima_factura
FROM account_move am
JOIN res_partner rp ON am.partner_id = rp.id
WHERE am.move_type = 'out_invoice'
  AND am.state = 'posted'
  AND am.company_id = 2
GROUP BY rp.id, rp.name
HAVING COUNT(*) > 2
ORDER BY total_con_iva DESC;
```

* **Resultado en pgAdmin (`Acme Corporation` con 3 facturas y `OpenWood` con 4 facturas en `company_id = 2`):**

  ![Resultado C2](capturas/4.png)

* **Comprobación en Odoo (Facturación → Clientes → Facturas, filtradas y agrupadas por cliente):**

  ![Comprobación C2 en Odoo](capturas/ej2_c2_odoo.png)

### Consulta C3 (`sql/C3.sql`) — Empresas sin ninguna factura (ni cliente ni proveedor)

```sql
SELECT
    e.id,
    e.name AS empresa
FROM res_partner e
WHERE e.is_company = true
  AND NOT EXISTS (
      SELECT 1
      FROM account_move am
      WHERE am.partner_id = e.id
         OR am.commercial_partner_id = e.id
  )
ORDER BY e.name;
```

![Resultado C3](capturas/5.png)

### Consulta C4 (`sql/C4.sql`) — Productos con referencia, nombre en español y precio

```sql
SELECT
    pt.default_code AS referencia,
    COALESCE(pt.name->>'es_ES', pt.name->>'en_US') AS nombre_producto,
    pt.list_price AS precio_venta
FROM product_template pt
ORDER BY pt.list_price DESC NULLS LAST, nombre_producto;
```

![Resultado C4](capturas/6.png)

### Vista V1 (`sql/V1.sql`) — Vista `v_mejores_clientes`

```sql
CREATE OR REPLACE VIEW v_mejores_clientes AS
SELECT
    rp.id AS cliente_id,
    rp.name AS cliente,
    COUNT(*) AS num_facturas,
    SUM(am.amount_untaxed) AS total_sin_iva,
    SUM(am.amount_total) AS total_con_iva,
    (CURRENT_DATE - MAX(am.invoice_date)::date) AS dias_desde_ultima_factura
FROM account_move am
JOIN res_partner rp ON am.partner_id = rp.id
WHERE am.move_type = 'out_invoice'
  AND am.state = 'posted'
  AND am.company_id = 2
GROUP BY rp.id, rp.name
HAVING COUNT(*) > 2;

SELECT *
FROM v_mejores_clientes
WHERE num_facturas >= 3;
```

![Resultado Vista V1](capturas/7.png)

### Preguntas del modelo de datos

* **Columna que enlaza una persona con su empresa:** La columna `parent_id` en la tabla `res_partner`, que actúa como clave foránea autorreferenciada apuntando al `id` del registro de la empresa padre.

* **Tres tablas relacionadas con `account_move`:** Según la definición SQL de la tabla en pgAdmin, `account_move` se relaciona, entre otras, con:

    1. `res_partner` (mediante `partner_id` / `commercial_partner_id`).

    2. `res_company` (mediante `company_id`).

    3. `account_journal` (mediante `journal_id`).

## Ejercicio 3. Modificación de datos (sobre `demo_rest`)

### Sentencias ejecutadas (`sql/M1.sql`)

```sql
-- 1. Creación de la tabla visitas_comerciales
CREATE TABLE visitas_comerciales (
    id SERIAL PRIMARY KEY,
    cliente_id INTEGER NOT NULL REFERENCES res_partner(id),
    fecha_visita DATE NOT NULL,
    resumen VARCHAR(200) NOT NULL,
    pedido_conseguido BOOLEAN NOT NULL DEFAULT false
);

-- 2. Inserción de tres visitas y actualización de una de ellas
INSERT INTO visitas_comerciales (cliente_id, fecha_visita, resumen)
VALUES
    (11, CURRENT_DATE - INTERVAL '10 days', 'Reunion inicial de presentacion'),
    (12, CURRENT_DATE - INTERVAL '5 days', 'Demostracion de producto y presupuesto'),
    (13, CURRENT_DATE - INTERVAL '2 days', 'Seguimiento de oferta comercial');

UPDATE visitas_comerciales
SET pedido_conseguido = true
WHERE id = 12;

-- 3. Borrado de una visita e intento de inserción con cliente inexistente
DELETE FROM visitas_comerciales
WHERE id = 13;

INSERT INTO visitas_comerciales (cliente_id, fecha_visita, resumen)
VALUES (99999999, CURRENT_DATE, 'Visita con cliente inexistente');

-- 4. Cambio de dominio de correo de una empresa y sus contactos
UPDATE res_partner
SET email = REPLACE(email, '@example.com', '@noexample.com')
WHERE email IS NOT NULL
  AND (id = 11 OR parent_id = 11);
```

### Capturas

* **Creación de `visitas_comerciales`:**

  ![Crear tabla visitas_comerciales](capturas/16.png)

* **Inserción, actualización y borrado en `visitas_comerciales`:**

  ![Insertar visitas](capturas/17.png)

  ![Actualizar visita](capturas/18.png)

  ![Borrar visita](capturas/19.png)

* **Error de integridad referencial (clave foránea `visitas_comerciales_cliente_id_fkey`):**

  ![Error de clave foránea](capturas/20.png)

* **Consulta de empresas y `UPDATE` de correos en `demo_rest`:**

  ![Consulta empresas res_partner](capturas/8.png)

  ![Update correos res_partner](capturas/22.png)

* **Ficha modificada en Odoo (`demo_rest` — `Ready Mat` y sus contactos con `@noexample.com`):**

  ![Ficha modificada en Odoo 1](capturas/21.jpg)

  ![Ficha modificada en Odoo 2](capturas/24.jpg)

### Respuestas breves

* **¿Por qué PostgreSQL rechaza la inserción?** Porque `cliente_id` tiene una restricción de clave foránea (`visitas_comerciales_cliente_id_fkey`) hacia `res_partner(id)`. Como `99999999` no existe en `res_partner`, PostgreSQL bloquea el `INSERT` para mantener la integridad referencial y evitar registros huérfanos.

* **¿Por qué no conviene modificar facturas directamente por SQL?** Porque escribir directamente en las tablas salta el ORM de Odoo: no se recalculan campos computados ni se ejecutan validaciones, no queda registro en el historial y se puede descuadrar la contabilidad.

## Ejercicio 4. Rendimiento (sobre `demo_rest`)

### Carga de datos (`sql/R1.sql`)

```sql
CREATE TABLE prueba_ventas AS
SELECT
    g AS id,
    (random() * 2000)::int AS cliente,
    now() - random() * interval '730 days' AS fecha,
    round((random() * 1500)::numeric, 2) AS importe
FROM generate_series(1, 5000000) AS g;

ANALYZE prueba_ventas;
```

### Medición antes y después del índice (`sql/R2.sql`)

```sql
-- Medición sin índice
EXPLAIN ANALYZE
SELECT *
FROM prueba_ventas
WHERE cliente = 1234
  AND fecha >= now() - interval '90 days';

-- Creación del índice compuesto
CREATE INDEX idx_prueba_ventas_cliente_fecha
ON prueba_ventas (cliente, fecha);

-- Medición con índice
EXPLAIN ANALYZE
SELECT *
FROM prueba_ventas
WHERE cliente = 1234
  AND fecha >= now() - interval '90 days';
```

### Capturas

* **Monitorización con `docker stats` durante la carga:**

  ![Docker stats](capturas/ej4_docker_stats.png)

* **Carga de 5.000.000 de filas y `ANALYZE` (`sql/R1.sql`):**

  ![Carga prueba_ventas y ANALYZE](capturas/25.png)

* **`EXPLAIN ANALYZE` sin índice:**

  ![Explain sin índice](capturas/ej4_explain_sin_indice.png)

* **`EXPLAIN ANALYZE` con índice (`Bitmap Heap Scan` + `Bitmap Index Scan on idx_prueba_ventas_cliente_fecha`, `Execution Time: 1.291 ms`):**

  ![Explain con índice](capturas/26.png)

### Comparativa y tiempos de ejecución

| Escenario | Tipo de recorrido | `Execution Time` |
| :--- | :--- | :--- |
| **Sin índice** | `Seq Scan` / `Parallel Seq Scan` *(completar según tu captura sin índice)* | *(completar según tu captura sin índice)* |
| **Con índice (`idx_prueba_ventas_cliente_fecha`)** | `Bitmap Heap Scan` / `Bitmap Index Scan on idx_prueba_ventas_cliente_fecha` | `1.291 ms` |

* **Tiempo total de `R1.sql` (creación y carga de 5.000.000 de filas + `ANALYZE`):** `6 secs 626 msec` (en `25.png` tras `ANALYZE prueba_ventas`; anotar también el tiempo de la creación si lo tienes separado).

* **Tiempo total de `CREATE INDEX`:** `2 secs 547 msec` (tiempo total del bloque en `26.png`; anotar el tiempo individual de `CREATE INDEX` si lo tienes separado).

### Conclusión

Durante la carga de los 5 millones de filas, el contenedor de PostgreSQL (`db`) concentró el mayor uso de CPU y memoria frente a Odoo. Crear y mantener un índice acelera mucho las búsquedas filtradas, pero cuesta espacio en disco y ralentiza las escrituras (`INSERT`, `UPDATE`, `DELETE`) al tener que actualizar el índice.

## Incidencias

| Síntoma | Causa probable | Solución |
| :--- | :--- | :--- |
| Error de sintaxis en `R1.sql` y `R2.sql` al copiar del enunciado | Erratas en el guion (`SELECT AS id` sin `g` y falta del signo `-` al restar intervalos a `now()`) | Corregir a `SELECT g AS id` y añadir `-` en `now() - random() * interval '730 days'` y `now() - interval '90 days'`. |
| Los totales de `C2` no coincidían inicialmente con Odoo | La base `demo` incluye más de una compañía y se mezclaban facturas | Filtrar por compañía (`AND am.company_id = 2`), `move_type = 'out_invoice'` y `state = 'posted'`. |
| Nombre de producto o país devuelto como JSON (`{"en_US": ...}`) | Campos traducibles almacenados en formato `JSONB` | Extraer el idioma con `->>` usando `COALESCE(name->>'es_ES', name->>'en_US')`. |

## Declaración de uso de IA

* **Herramienta utilizada:** Gemini (Google).

* **Finalidad:** Apoyo para revisar sentencias SQL, detectar erratas del enunciado, organizar el `README.md` y ubicar las capturas de la práctica.

* **Cambios realizados sobre la salida:** Se ejecutaron y comprobaron las consultas en pgAdmin y Odoo sobre `demo` y `demo_rest`, ajustando identificadores (`company_id`, `id` de `res_partner`, dominios de correo), sentencias y datos reales de las capturas.