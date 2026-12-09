# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Run it with Docker

Copy `.env.example` to `.env` and choose a password for PostgreSQL. Then, from the repository:

    docker compose up --build

The page is at http://localhost:8080 and the API is at http://localhost:8000. Load the CSV into that database (use the password from `.env`):

    DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

teunschulten-cmd
