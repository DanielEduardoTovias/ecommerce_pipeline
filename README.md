#  --- README PARA RAMA MASTER ---

## ----------    SCRIPT: connection_engine.py

## Conexión a PostgreSQL (`connection_engine.py`)
Crea el motor de conexión de SQLAlchemy para PostgreSQL utilizando credenciales cargadas desde `datos_acceso.env` en la raíz del proyecto.
### Variables de entorno (`datos_acceso.env`)
```env
DB_USER=tu_usuario
DB_PASS=tu_password
DB_HOST=tu_host_o_ip
DB_PORT=5432
DB_NAME=tu_base_de_datos
```
### Funcionamiento
1. **Ruta base:** Ubica `datos_acceso.env` tres niveles arriba del archivo actual (`parents[3]`), evitando rutas absolutas fijas entre sistemas operativos.
2. **Motor SQLAlchemy:** Construye la URL `postgresql+psycopg2://...` e instancia `engine`.
3. **Verificación:** Ejecuta `SELECT version();` para comprobar la conexión con el servidor.



## ----------    SCRIPT: extract_table.py

### Extracción de tablas a DataFrame

Extrae una tabla completa de PostgreSQL como `pandas.DataFrame` usando el `engine` de SQLAlchemy.

* **Función `extraer_tabla(engine, nombre_tabla)`:** Ejecuta `pd.read_sql_table(nombre_tabla, con=engine)` y retorna el DataFrame.
* **Ejecución directa:** Extrae la tabla `productos` e imprime su contenido en consola.


## ----------    SCRIPT: extract_table.py

#### Extracción a DataFrame

* Lee una tabla completa de PostgreSQL en un `pandas.DataFrame` vía `extraer_tabla(engine, nombre_tabla)` (`pd.read_sql_table`).
* Al correr el script, carga y muestra la tabla `productos` en consola.



####   --------------------  help codes: extract.stmt

#### Extracción de `productos` con SQL (`pd.read_sql`)

* Ejecuta `SELECT * FROM productos` mediante `sqlalchemy.text` y `pd.read_sql` dentro de `extraer_tabla_productos(engine)` para retornar un `pandas.DataFrame`.
* Incluye consultas comentadas de referencia para filtrar rangos de `precio_base_producto` o consultar otras tablas.

####   --------------------  help codes: insert.stmt

#### Inserción de registros en `productos`

* Refleja la tabla `productos` desde la base de datos con `MetaData` y `autoload_with=engine`.
* Ejecuta `productos.insert()` con una lista de diccionarios dentro de `engine.begin()` para confirmar la transacción e informar cuántos registros se insertaron.


####   --------------------  help codes: join_validate_id_producto.stmt

#### Consulta con `JOIN` y límite de filas a DataFrame

* Ejecuta una consulta SQL con `JOIN` y `LIMIT 10` mediante `sqlalchemy.text` y `pd.read_sql` usando el `engine` de conexión.
* Imprime el `pandas.DataFrame` resultante en consola.


####   --------------------  help codes: read_parquet_files.stmt

#### Lectura e inspección de archivos Parquet

* Carga un archivo `.parquet` en un `pandas.DataFrame` mediante `pd.read_parquet(...)`.
* Imprime columnas, conteos de no nulos y tipos de datos con `df_parquet.info()`.



####   --------------------  help codes: truncate_table.stmt

Ejecuta un TRUNCATE TABLE ... CASCADE sobre la tabla indicada en la base de datos y confirma la transacción explícitamente:
Limpieza en cascada: Envía TRUNCATE TABLE variantes_producto CASCADE; mediante sqlalchemy.text para vaciar la tabla y propagar el truncado a tablas dependientes por llave foránea.
Confirmación de cambios: Abre una conexión con engine.connect(), ejecuta la sentencia y llama a conn.commit() para hacer permanente la operación.

#### Truncado de tabla en cascada
* Ejecuta `TRUNCATE TABLE variantes_producto CASCADE;` mediante `sqlalchemy.text` usando el `engine` de conexión.
* Confirma la transacción con `conn.commit()` para vaciar la tabla y sus dependencias referenciales.








