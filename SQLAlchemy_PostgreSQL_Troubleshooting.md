# Data Visualisation – PostgreSQL Connection Fix

**Mango 301126 | Notebook `3_Fetching_the_data.ipynb`**

## Error

```text
ModuleNotFoundError: No module named 'psycopg'
```

This can occur at `create_engine(DB_STRING)` in the SQLAlchemy section. SQLAlchemy 2.1 changed its default PostgreSQL driver from `psycopg2` to `psycopg` (version 3). Our repository installs `psycopg2-binary`, so the default driver may not be available. This error happens before the database connection is established.

## Recommended fix

1. Open your actual `.env` file in the project root (not `.env.example`). If you do not have one yet, make a copy of `.env.example` named `.env` and fill in the credentials provided by your coaches.
2. In the `DB_STRING` line, change only the URL prefix from `postgresql://` to `postgresql+psycopg2://`.

Before:
```dotenv
DB_STRING=postgresql://<username>:<password>@<host>:5432/postgres
```

After:
```dotenv
DB_STRING=postgresql+psycopg2://<username>:<password>@<host>:5432/postgres
```

Keep your actual credentials and host unchanged. The angle-bracket values above are placeholders, not actual credentials.

3. Save `.env`.
4. Open `3_Fetching_the_data.ipynb` and select the project's `.venv` kernel.
5. Restart the kernel and run the notebook again from the beginning. If dependencies are missing, run `uv sync` in the project root first.
6. The engine-creation cell should now print `Engine created!`. Run the following query cell to verify that the database connection actually works.

## Alternative (only if needed)

If you prefer the newer default driver instead, install it in the project environment:

```bash
uv add "psycopg[binary]"
```

Then use the original `postgresql://` URL, restart the kernel and rerun the notebook. This changes the project's dependencies, so the first fix is preferred for this exercise. You do not need to use both fixes.

**Important:** Never share or commit your actual `.env` file or database credentials to GitHub or Discord.

Reference: [SQLAlchemy 2.1 PostgreSQL documentation](https://docs.sqlalchemy.org/en/21/dialects/postgresql.html)
