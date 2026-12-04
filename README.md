<p align="center"><b>Español</b> · <a href="README.en.md">English</a></p>

# LLMQL

Pregunta a tu base de datos en español o inglés y obtén el SQL y el resultado. Un modelo local genera la consulta (Ollama) y **la seguridad no depende del modelo ni del código, sino de la base de datos**: LLMQL se conecta con un usuario que solo puede hacer `SELECT`.

```text
$ python consulta_cli.py "¿Cuántas ventas hubo el último mes?"
Generated SQL: SELECT COUNT(*) FROM ventas WHERE fecha >= DATE_SUB(CURDATE(), INTERVAL 1 MONTH)
Result: 150
```

*(Salida ilustrativa.)*

## Cómo funciona

```text
pregunta ──► sql_generator.py ──► ¿empieza por SELECT? ──► db_connector.py ──► MySQL / MariaDB
              (Ollama, local)       primera capa              usuario solo SELECT
                                                              ▲ la barrera real
                  logger.py: cada pregunta y SQL generado → logs/consultas.log
```

| Pieza | Qué hace |
|:--|:--|
| `consulta_cli.py` | CLI con [Typer](https://typer.tiangolo.com/). Acepta la pregunta como argumento o la pide por teclado. |
| `sql_generator.py` | Pide el SQL al modelo con un *system prompt* y rechaza cualquier respuesta que no empiece por `SELECT`. |
| `db_connector.py` | Conecta con `mysqlclient` leyendo credenciales de `.env`. |
| `logger.py` | Registra preguntas y SQL en `logs/consultas.log` y errores de BD en `logs/db_errors.log`. Nunca registra credenciales. |

## Seguridad

Validar en Python que la consulta empiece por `SELECT` no basta: hay consultas que empiezan así y aun así son peligrosas (`SELECT ... INTO OUTFILE`, funciones con efectos secundarios). Por eso el diseño sigue el principio de mínimo privilegio:

- **La base de datos es la barrera.** Con un usuario que solo tiene `SELECT`, cualquier escritura, borrado o exportación falla en MySQL, sea cual sea el SQL que invente el modelo.
- **Defensa en profundidad.** El código comprueba el formato como primera capa, pero no es la garantía.
- **Auditoría.** Todo el SQL generado queda registrado para revisarlo después.
- **Cambiar de modelo no cambia el riesgo.** La protección es independiente del modelo.

## Instalación

Requisitos: Python 3.12 o superior, MySQL o MariaDB y [Ollama](https://ollama.com/) con el modelo instalado.

```bash
git clone https://github.com/virtuanista/llmql.git
cd llmql
pip install -r requirements.txt
ollama pull qwen2:7b
```

Crea un usuario de solo lectura (limita `SELECT` a las tablas que quieras exponer si necesitas menos alcance):

```sql
CREATE USER 'llmql_readonly'@'localhost' IDENTIFIED BY 'contraseña_segura';
GRANT SELECT ON llmql.* TO 'llmql_readonly'@'localhost';
FLUSH PRIVILEGES;
```

Copia `example.env` como `.env` y rellénalo con ese usuario:

```text
DB_HOST=localhost
DB_USER=llmql_readonly
DB_PASSWORD=contraseña_segura
DB_NAME=llmql
```

## Uso

```bash
python consulta_cli.py "Ventas del último mes"
python consulta_cli.py            # pide la pregunta por teclado
```

Si el modelo devuelve algo que no es un `SELECT`, se rechaza antes de llegar a la base de datos y la CLI termina con código 1:

```text
Error: La respuesta generada no es una consulta SQL válida: DELETE FROM ventas
```

## Cambiar de modelo

El modelo está en `sql_generator.py` (`qwen2:7b` por defecto). Cualquier modelo de Ollama sirve cambiando el nombre; para otro motor basta con sustituir `generate_sql()` y mantener la comprobación.

## Limitaciones y siguientes pasos

Es un prototipo funcional, no un producto:

- No envía el esquema de la base al modelo, así que la precisión depende de que los nombres de tablas y columnas sean obvios.
- No hay tests ni una evaluación de precisión publicada.
- Solo MySQL y MariaDB.

Siguiente iteración: pasar al modelo el esquema real de la base, añadir tests y un conjunto de preguntas con SQL esperado para medir la precisión, y probar DuckDB.

## Licencia

[MIT](LICENSE) © 2025 Pepe Alvar
