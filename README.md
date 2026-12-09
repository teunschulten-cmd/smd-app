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

I acknowledge the use of Cursor's AI coding agent (https://cursor.com) for labs 6 to 11 (checkpoints 2 to 4), and of ChatGPT (https://chatgpt.com) and Claude (https://claude.ai) to help me with parts of the labs and to review checkpoints 2 to 4 against the lab checklists before I submitted them.

Labs 1 to 5 (checkpoint 1) I did without the agent: the first version of the ledger, this README and the roadmap are my own commits.

For each of labs 6 to 11, I worked in these steps:

1. I read the lab and worked on parts of it myself with Claude.
2. I decided how to split the work into feature branches and pull requests.
3. I gave the agent my prompt, built from the lab's text and checklist, with the request to implement it step by step in a feature branch. The agent wrote the code and made the commits.
4. I reviewed, ran and tested the change locally on my laptop.
5. When something did not work or did not match the checklist, I told the agent what failed and had it correct the change before going on.
6. I checked the result myself against the lab's checklist. Once I approved it, the agent opened and merged the pull request.

Before I submitted each checkpoint, I asked ChatGPT and Claude: "Review this checkpoint against the lab specs and checklist and list concrete fixes with file and line."

## Author

teunschulten-cmd
