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

## Use of AI

I acknowledge the use of Cursor's AI coding agent (https://cursor.com) for labs 6 to 11 (checkpoints 2 to 4). Labs 1 to 5 (checkpoint 1) I did without the agent: the first version of the ledger, this README and the roadmap are my own commits. For labs 6 to 11 I wrote the prompts myself, based on each lab's instructions and checklist, and decided how to split the work into feature branches and pull requests. I reviewed, ran and tested every change locally on my laptop before each pull request was opened, which is why the pull requests were merged right after they were opened. I also used ChatGPT (https://chatgpt.com) and Claude (https://claude.ai) to review checkpoints 2 to 4 against the lab checklists before I submitted them.

## Author

teunschulten-cmd
