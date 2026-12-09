# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

reemmirza

## Run it with Docker

The whole application runs in containers: the API, PostgreSQL and nginx serving the web page.

1. Copy `.env.example` to `.env` and choose your own password in `.env` (it is never committed):

       cp .env.example .env

2. Start everything:

       docker compose up --build

3. Open the page at http://localhost:8080. The API is at http://localhost:8000 (its documentation at http://localhost:8000/docs).

4. Load the CSV file into PostgreSQL, from your laptop, with the password of your `.env`:

       DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

`docker compose down` stops the application. The data is kept in the volume `pgdata`, so it survives `down` and `up`; `docker compose down -v` deletes it.
