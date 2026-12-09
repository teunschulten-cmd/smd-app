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

I acknowledge the use of Cursor's AI coding agent (https://cursor.com) for labs 6 to 11 (checkpoints 2 to 4), and of ChatGPT (https://chatgpt.com) and Claude (https://claude.ai) to review those checkpoints against the lab checklists before I submitted them.

What I did myself:

- Labs 1 to 5 (checkpoint 1), without the coding agent and with help from ChatGPT and Claude: the first version of the ledger, this README and the roadmap are my own commits.
- For labs 6 to 11, I first tried each lab's tasks myself and brought in the agent when I got stuck or my own attempt did not work.
- I wrote every prompt myself, based on each lab's instructions and checklist.
- I decided how to split the work into feature branches and pull requests.
- I reviewed, ran and tested every change locally on my laptop.
- When something did not work or did not match the checklist, I rejected it and had the agent correct it before going on.

What the agent did: it wrote the code that is committed for labs 6 to 11, made the commits, and opened and merged each pull request once I had approved the change locally.

The prompts used, once I brought in the agent, include: the text and checklist of each lab, with the request to implement it step by step in a feature branch and open a pull request; and "Review this checkpoint against the lab specs and checklist and list concrete fixes with file and line."

## Author

teunschulten-cmd
