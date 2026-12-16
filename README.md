# Base de datos para el punto de venta de una tienda de Abarrotes

**Proyecto de Base de Datos - Diciembre 2026**
Realizado por: Angélica González Toledano

Base de datos relacional en **MySQL 8.4**, desplegada en **contenedores Docker** y conectada mediante una **API REST (FastAPI)** con CRUD completo, registro de ventas con control de inventario y **10 consultas clave**.

---

## 1. ¿De qué trata el proyecto?

Centraliza la operación diaria de una tienda de abarrotes de barrio:

1. **Catálogo e inventario:** productos con precio, existencias y categoría (lácteos, despensa, bebidas, botanas, limpieza).
2. **Ventas de mostrador:** cada venta puede llevar muchos productos, se atiende por un empleado y puede registrarse a nombre de un cliente o quedar como venta anónima.
3. **Reportes para decidir:** corte del día, qué resurtir, qué se vende más, quién compra más y qué mercancía no se mueve.

### El problema que resuelve

En muchas tiendas pequeñas las ventas y el inventario se llevan en una libreta o de memoria. Eso provoca tres fallas habituales: **no saber qué hay que resurtir hasta que se acaba**, **no saber qué productos realmente dejan dinero** y **no poder reconstruir una venta pasada** si cambió un precio.

| Problema habitual | Solución en este proyecto |
|---|---|
| El inventario no se descuenta solo | Al registrar una venta (`POST /ventas`) el stock baja automáticamente, dentro de una transacción. |
| No se sabe qué resurtir | Consulta 2 (`stock-bajo`) lista lo que está por agotarse. |
| No se sabe qué conviene vender | Consultas 5, 8 y 9: más vendidos, ingresos por categoría y mercancía sin movimiento. |
| Cambiar un precio altera las ventas viejas | Cada línea guarda su `precio_unitario` congelado. |
| Cuentas y cortes a mano | El total de cada venta y el corte del día se calculan con SQL, nunca se capturan. |

---

## 2. Cómo ejecutarlo

**Requisito:** tener Docker Desktop (o Docker Engine con Compose) instalado.

```bash
cp .env.example .env          # variables de entorno (solo la primera vez)
docker compose up -d --build
```

| Qué | Dirección |
|---|---|
| Documentación interactiva de la API (Swagger) | http://localhost:8000/docs |
| MySQL desde tu equipo (Workbench, DBeaver) | `localhost:3307`, usuario `root`, contraseña `rootpass`, base `abarrotes` |

> Los puertos del equipo (`8000` para la API y `3307` para MySQL) se cambian en el archivo `.env`; MySQL usa el `3307` y no el `3306` para no chocar con un MySQL instalado localmente.

La primera vez, MySQL ejecuta los scripts de `db/` en orden alfabético: `01_schema.sql` crea las tablas y `02_datos.sql` carga **datos de ejemplo**. La API espera a que la base de datos esté lista (`healthcheck`) antes de arrancar.

**Comandos útiles**

```bash
docker compose ps                  # ver el estado de los contenedores
docker compose logs -f api         # ver los mensajes de la API
docker compose down                # apagar (conserva los datos)
docker compose down -v             # apagar y BORRAR los datos (vuelve a cargar db/*.sql)

# entrar a MySQL y correr las consultas a mano
docker exec -it abarrotes_db mysql -uroot -prootpass abarrotes
```

> Los scripts de `db/` solo se ejecutan cuando el volumen de datos no existe. Si los modificas, usa `docker compose down -v` y vuelve a levantar.
> El código de `app/` está montado como volumen y Uvicorn corre con `--reload`: editar `main.py` se refleja en segundos sin reconstruir la imagen. Si cambias `requirements.txt` sí hay que usar `--build`.

Las credenciales son de demostración y el archivo `.env` no se sube al repositorio (`.gitignore`); en un entorno real irían en un gestor de secretos.

---

## 3. Estructura del repositorio

```
abarrotes-pos/
├── docker-compose.yml      # servicios: db (MySQL 8.4) y api (FastAPI)
├── Dockerfile              # imagen de la API
├── requirements.txt
├── .env.example            # plantilla de variables (copiar a .env)
├── consultas.sql           # las 10 consultas clave, listas para ejecutar
├── README.md
├── db/
│   ├── 01_schema.sql       # tablas, llaves primarias y foráneas
│   ├── 02_datos.sql        # datos de ejemplo
│   └── charset.cnf         # utf8mb4 (acentos y ñ)
├── docs/
│   ├── modelo_er.png       # diagrama Entidad-Relación
│   └── modelo_er.dbml      # código fuente del diagrama (dbdiagram.io)
└── app/
    ├── db.py               # conexión a MySQL
    ├── consultas.py        # las 10 consultas (fuente única)
    └── main.py             # endpoints: CRUD, ventas y consultas
```

---

## 4. Modelo Entidad-Relación

![Modelo E-R](docs/modelo_er.png)

```mermaid
erDiagram
    CLIENTES  |o--o{ VENTAS : realiza
    EMPLEADOS ||--o{ VENTAS : atiende
    VENTAS    ||--|{ DETALLE_VENTA : contiene
    PRODUCTOS ||--o{ DETALLE_VENTA : "se vende en"
```

### Cardinalidades

| Relación | Cardinalidad | Lectura |
|---|---|---|
| clientes - ventas | 0..1 a N | Un cliente puede tener muchas ventas. Una venta tiene como máximo un cliente (puede ser venta de mostrador, sin cliente). |
| empleados - ventas | 1 a N | Cada venta la atiende exactamente un empleado. |
| ventas - detalle_venta | 1 a 1..N | Una venta tiene al menos una línea. |
| productos - detalle_venta | 1 a N | Un producto puede aparecer en muchas líneas de venta (o en ninguna). |

`detalle_venta` resuelve la relación **muchos a muchos** entre `ventas` y `productos`, y además guarda datos propios de la relación: `cantidad` y `precio_unitario`.

---

## 5. Modelo relacional

(PK = llave primaria, FK = llave foránea)

| Tabla | Columnas |
|---|---|
| `productos` | **id** (PK), nombre, precio, stock, categoria |
| `clientes` | **id** (PK), nombre, telefono (NULL) |
| `empleados` | **id** (PK), nombre, puesto |
| `ventas` | **id** (PK), fecha, cliente_id (FK, NULL), empleado_id (FK) |
| `detalle_venta` | **id** (PK), venta_id (FK), producto_id (FK), cantidad, precio_unitario |

---

## 6. Decisiones de diseño

- **Tabla intermedia con datos propios.** `detalle_venta` no solo une ventas con productos: guarda la `cantidad` y el `precio_unitario` de esa línea.
- **`precio_unitario` congelado.** Parece repetir el precio del catálogo, pero es intencional: si mañana sube el aceite, las ventas antiguas no cambian.
- **El total no se guarda, se calcula.** Una columna `total` en `ventas` podría quedar inconsistente con sus líneas. Se obtiene siempre con `SUM(cantidad * precio_unitario)`.
- **Cliente opcional.** `ventas.cliente_id` admite `NULL` porque la mayoría de las ventas de una tienda son de mostrador. El empleado, en cambio, es obligatorio (`NOT NULL`).
- **Integridad referencial.** Las llaves foráneas impiden vender un producto inexistente o borrar un cliente, empleado o producto que ya tiene ventas (la API responde `409`).
- **Tipos de dato.** `DECIMAL(8,2)` para dinero (nunca `FLOAT`, que pierde centavos), `INT` para cantidades y existencias, y `VARCHAR` para `telefono`, porque es un identificador con el que no se opera (conserva ceros y símbolos).
- **Categoría como texto.** Simplifica el modelo a 5 tablas; la contrapartida es que hay que escribir la categoría igual siempre. En un sistema más grande sería su propia tabla.
- **Transacciones.** `POST /ventas` crea la venta, sus líneas y descuenta el stock en una sola transacción: si un producto no existe o no alcanza el stock, no se guarda nada. Se usa `SELECT ... FOR UPDATE` para que dos ventas simultáneas no vendan la misma existencia.
- **Seguridad básica.** Todas las consultas están parametrizadas (`%s`), lo que evita la inyección SQL, y los datos de entrada se validan con Pydantic (precio mayor a 0, cantidad mayor a 0, etc.).

---

## 7. API REST (CRUD)

Documentación y pruebas en http://localhost:8000/docs.

| Recurso | Endpoints |
|---|---|
| Productos | `POST /productos`, `GET /productos` (`?nombre=`), `GET/PUT/DELETE /productos/{id}` |
| Clientes | `POST /clientes`, `GET /clientes`, `GET/PUT/DELETE /clientes/{id}` |
| Empleados | `GET /empleados` (solo lectura, para conocer los ids al vender) |
| Ventas | `POST /ventas`, `GET /ventas`, `DELETE /ventas/{id}` (anula y devuelve el stock) |
| Consultas | `GET /consultas/...` (ver sección 8) |

`DELETE` de productos y clientes elimina de verdad y responde `409` si el registro ya tiene ventas, por la llave foránea. Una mejora posible sería agregar una columna `activo` para desactivar en lugar de borrar.

### Ejemplo: crear un producto

```bash
curl -X POST http://localhost:8000/productos \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Sal 1 kg","precio":16,"stock":40,"categoria":"Despensa"}'
```

### Ejemplo: registrar una venta

```bash
curl -X POST http://localhost:8000/ventas \
  -H "Content-Type: application/json" \
  -d '{
    "cliente_id": 1,
    "empleado_id": 1,
    "items": [
      {"producto_id": 1, "cantidad": 2},
      {"producto_id": 4, "cantidad": 1}
    ]
  }'
```

Los precios los pone el servidor leyendo el catálogo. Responde el `id` de la venta y su `total` ($81.00 con los datos de ejemplo). Si se pide más cantidad de la que hay en existencia, responde `422` y no se guarda nada. `cliente_id` es opcional: si se omite, es venta de mostrador.

---

## 8. Las 10 consultas clave

Están en [`consultas.sql`](consultas.sql) y también disponibles como endpoints.

| # | Consulta | ¿Qué responde? | Endpoint | Conceptos de SQL |
|---|---|---|---|---|
| 1 | **Corte del día** | ¿Cuántas ventas, artículos y pesos se vendieron en un día? | `GET /consultas/corte-dia?fecha=2026-12-14` | SUM, COUNT(DISTINCT), filtro por rango de fechas |
| 2 | **Productos con stock bajo** | ¿Qué hay que resurtir? | `GET /consultas/stock-bajo?umbral=10` | WHERE con comparación, ORDER BY de dos columnas |
| 3 | **Valor del inventario por categoría** | ¿Cuánto dinero hay invertido en mercancía, por categoría? | `GET /consultas/valor-inventario` | GROUP BY, COUNT, SUM de una expresión (precio x stock) |
| 4 | **Ticket de una venta** | ¿Qué se vendió, a qué precio y cuál fue el total? | `GET /consultas/ticket/{id}` | JOIN de tres tablas, LEFT JOIN, COALESCE, subtotal calculado |
| 5 | **Productos más vendidos** | ¿Qué productos salen más y cuánto dejan? | `GET /consultas/mas-vendidos?limite=5` | JOIN, GROUP BY, SUM, ORDER BY DESC, LIMIT |
| 6 | **Ventas por empleado** | ¿Cuánto ha vendido cada empleado (incluso quien no ha vendido)? | `GET /consultas/ventas-por-empleado` | LEFT JOIN encadenado, COUNT(DISTINCT), COALESCE |
| 7 | **Mejores clientes** | ¿Quiénes compran más y cuántas veces? | `GET /consultas/mejores-clientes?limite=3` | JOIN, GROUP BY, SUM, LIMIT |
| 8 | **Ingresos por categoría** | ¿Qué categorías dejan al menos cierto monto? | `GET /consultas/ingresos-categoria?minimo=500` | GROUP BY, HAVING sobre un agregado |
| 9 | **Productos sin ventas** | ¿Qué mercancía nunca se ha vendido? | `GET /consultas/sin-ventas` | LEFT JOIN + IS NULL (anti-join) |
| 10 | **Historial de un cliente** | ¿Qué ha comprado un cliente y cuánto fue cada vez? | `GET /consultas/historial-cliente/{id}` | JOIN, GROUP BY por venta, ORDER BY fecha DESC |

### Resultados esperados con los datos de ejemplo

| Consulta | Debe mostrar |
|---|---|
| 1. Corte del día (2026-12-14) | 3 ventas, 19 artículos, $372.50 |
| 2. Stock bajo (umbral 10) | Cloro 1 L (4), Atún en lata (6) y Queso panela (8) |
| 3. Valor del inventario | Despensa $6,122.00; Lácteos $2,681.00; Bebidas $2,670.00; Botanas $2,500.00; Limpieza $2,224.00 |
| 4. Ticket de la venta 3 | Fonda La Esquina, atendió Rosario Pérez. Arroz 5 x $28.00, Frijol 5 x $38.00, Aceite 2 x $42.00, Azúcar 3 x $30.00; total $504.00 |
| 5. Más vendidos | Leche entera (13), Arroz (8), Refresco cola (8), Huevo (7), Papas fritas (7) |
| 6. Ventas por empleado | Rosario Pérez: 8 ventas, $1,559.00. Iván Morales: 5 ventas, $531.00. Elena Ríos y Hugo Castillo: 0 ventas, $0 |
| 7. Mejores clientes | Fonda La Esquina $1,003.00 (2 compras), Rosa Jiménez $366.00 (3), Ernesto Vargas $288.50 (2) |
| 8. Ingresos por categoría (`minimo=500`) | Despensa $803.50 y Lácteos $721.50. Con `minimo=0` salen las 5 categorías (Limpieza, la menor, $143.00) |
| 9. Sin ventas | Jabón de barra y Jugo de naranja 1 L |
| 10. Historial del cliente 1 | Rosa Jiménez: venta 11 ($137.00), venta 6 ($103.00) y venta 1 ($126.00); total $366.00 |

---

## 9. Guion sugerido para la demostración

1. `docker compose up -d --build` y abrir http://localhost:8000/docs.
2. **Catálogo:** `GET /productos?nombre=leche` para mostrar la búsqueda parcial.
3. **CRUD:** crear un producto con `POST /productos`, modificarlo con `PUT` y borrarlo con `DELETE`. Intentar borrar un producto con ventas (por ejemplo el 1) y mostrar el `409` de la llave foránea.
4. **Venta:** registrar una con `POST /ventas`, ver su ticket en `/consultas/ticket/{id}` y comprobar en `GET /productos/{id}` que el stock bajó.
5. **Error a propósito:** pedir más unidades de las que hay (`422`) y mostrar que la transacción no deja nada a medias.
6. Correr algunas consultas de `consultas.sql` en MySQL y explicarlas.

---

## 10. Tecnologías

MySQL 8.4 (InnoDB) · Python 3.12 · FastAPI · Uvicorn · PyMySQL · Docker y Docker Compose.
