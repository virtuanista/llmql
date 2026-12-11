<p align="center"><a href="README.md">Español</a> · <b>English</b></p>

<img src="docs/hero.webp" width="100%" alt="LLMQL in the terminal: a natural-language question, the generated SQL and the result">

<h1 align="center">LLMQL</h1>

<p align="center">Ask your database in natural language and get the SQL and the result, with a local model and a read-only user.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Python-3.12+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.12+">
  <img src="https://img.shields.io/badge/Ollama-local-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama">
  <img src="https://img.shields.io/badge/MySQL%20%2F%20MariaDB-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL / MariaDB">
</p>

## What it is

Ask your database in Spanish or English and get the SQL and the result. A local model (Ollama) writes the query and **security depends on neither the model nor the code, but on the database**: LLMQL connects with a user that can only run `SELECT`.

```text
$ python consulta_cli.py "How many sales were there last month?"
Generated SQL: SELECT COUNT(*) FROM ventas WHERE fecha >= DATE_SUB(CURDATE(), INTERVAL 1 MONTH)
Result: 150
```

*(Illustrative output.)*

## Features

- **Local model.** The SQL is written by an [Ollama](https://ollama.com/) model on your machine (`qwen2:7b` by default).
- **The database is the barrier.** With a user that only has `SELECT`, any write, delete or export fails in MySQL, whatever SQL the model invents.
- **Defense in depth.** As a first layer the code rejects any answer that does not start with `SELECT`, but it is not the guarantee.
- **Audit.** Every question and its accepted SQL are logged to `logs/consultas.log` for later review; credentials are never logged.
- **Changing the model does not change the risk.** The protection is independent of the model.

### Why checking for `SELECT` is not enough

Checking in Python that a query starts with `SELECT` is not enough: some queries start that way and are still dangerous (`SELECT ... INTO OUTFILE`, functions with side effects). The design follows least privilege and leaves the final word to the database permissions.

## Getting started

Requirements: Python 3.12 or later, MySQL or MariaDB, and [Ollama](https://ollama.com/) with the model installed.

```bash
git clone https://github.com/virtuanista/llmql.git
cd llmql
pip install -r requirements.txt
ollama pull qwen2:7b
```

Create a read-only user (limit `SELECT` to specific tables if you need less reach):

```sql
CREATE USER 'llmql_readonly'@'localhost' IDENTIFIED BY 'a_strong_password';
GRANT SELECT ON llmql.* TO 'llmql_readonly'@'localhost';
FLUSH PRIVILEGES;
```

Copy `example.env` to `.env` (in the same folder as the code) and fill it in with that user:

```text
DB_HOST=localhost
DB_USER=llmql_readonly
DB_PASSWORD=a_strong_password
DB_NAME=llmql
```

Then ask:

```bash
python consulta_cli.py "Sales last month"
python consulta_cli.py            # asks for the question
```

If the model returns anything other than a `SELECT`, it is rejected before reaching the database and the CLI exits with code 1:

```text
Error: La respuesta generada no es una consulta SQL válida: DELETE FROM ventas
```

## How it works

```text
question ──► sql_generator.py ──► starts with SELECT? ──► db_connector.py ──► MySQL / MariaDB
              (Ollama, local)      first layer              SELECT-only user
                                                            ▲ the real barrier
                  logger.py: every question and its accepted SQL → logs/consultas.log
```

| Piece | What it does |
|:--|:--|
| [`consulta_cli.py`](consulta_cli.py) | CLI built with [Typer](https://typer.tiangolo.com/). Takes the question as an argument or asks for it. |
| [`sql_generator.py`](sql_generator.py) | Asks the model for SQL with a system prompt and rejects any answer that does not start with `SELECT`. |
| [`db_connector.py`](db_connector.py) | Connects with `mysqlclient`, reading credentials from `.env`. |
| [`logger.py`](logger.py) | Logs questions and SQL to `logs/consultas.log` and DB errors to `logs/db_errors.log`. It never logs credentials. |

**Changing the model.** The model is set in `sql_generator.py` (`qwen2:7b` by default). Any Ollama model works by changing the name; for another engine, replace `generate_sql()` and keep the check.

### Limitations and next steps

This is a working prototype, not a product:

- It does not send the database schema to the model, so accuracy depends on table and column names being obvious.
- There are no tests and no published accuracy evaluation.
- MySQL and MariaDB only.

Next iteration: pass the real schema to the model, add tests and a question set with expected SQL to measure accuracy, and try DuckDB.

## License

[MIT](LICENSE) © 2025 Pepe Alvar

---

<p align="center">Made by <a href="https://github.com/virtuanista">Pepe Alvar</a> · <a href="https://virtuanista.github.io/en/">Portfolio</a> · <a href="https://virtuanista.github.io/en/p/llmql/">Project page</a></p>
