# Query Log Analyser

Practice SQL on real‑world style flight price data

---

## Overview

Query Log Analyser is a full‑stack playground for learning and practising SQL, with an emphasis on understanding how good your queries really are.

It exposes a flight prices dataset (routes, airlines, airports, dates, fares, and more) behind a safe API so that users can:

- Write and run SQL queries in the browser
- See how long each query takes to run and how many rows it touches
- Explore how different query shapes affect performance and results
- Learn by example with curated exercises and challenges
- Inspect query history and refine their queries over time

The goal is to feel like you are querying a real analytics database without needing any local DB setup.

## Key Features

- **Flight prices dataset** – realistic schema including flights, airports, airlines, and fares
- **In‑browser SQL editor** – run queries directly from the frontend
- **Query analytics** – capture execution time, row counts, and basic health checks for every query
- **Optimization insight** – highlight potential improvements such as unnecessary columns, filters that can be pushed down, and more (depending on your implementation)
- **Safe backend gateway** – Node.js API layer to validate and execute SQL
- **Query history** – track, re‑run, and tweak previous queries (planned)
- **Pre‑built challenges** – beginner → advanced SQL exercises (planned)
- **Supabase‑backed persistence** – easy to host and manage the training database

## Tech Stack

- **Frontend**: React + Vite
- **Styling**: CSS (App.css, index.css)
- **Backend**: Node.js / Express (server.js)
- **Database**: Supabase (PostgreSQL) – configured via `backend/config/supbase.js`
- **Tooling**: ESLint, Vite dev server

## Project Structure

```bash
logQueryAnalsyser/
├── backend/
│   ├── package.json        # Backend dependencies & scripts
│   ├── server.js           # Express server entrypoint
│   ├── config/
│   │   └── supbase.js      # Supabase client / DB config
│   ├── controllers/        # Request handlers for queries & logs
│   ├── routes/             # API routes (e.g. /query, /history)
│   └── utility/            # Shared helpers (validation, formatting, etc.)
├── frontend/
│   ├── package.json        # Frontend dependencies & scripts
│   ├── vite.config.js      # Vite configuration
│   ├── public/             # Static assets
│   └── src/
│       ├── main.jsx        # React app bootstrap
│       ├── App.jsx         # Root UI & layout
│       ├── App.css         # Component‑level styles
│       ├── index.css       # Global styles
│       └── assets/         # Logos, images, etc.
└── readme.md               # You are here
```

## Using the App

Typical flow for a learner:

1. Open the React app in the browser.
2. Review the available **tables & schema** (e.g. flights, airports, airlines, prices).
3. Write a SQL query in the editor (e.g. `SELECT * FROM flights LIMIT 10;`).
4. Run the query and inspect the **results grid**, **execution time**, and any **analysis or optimization notes** returned by the backend.
5. Iterate on the query, explore aggregates, joins, filters, and window functions, and watch how the metrics change.
6. (Optional) Pick a challenge and attempt to solve it with SQL.

### Query Analytics & Optimization

Beyond simply returning rows, the analyser is designed to help you build an intuition for how databases behave under different workloads. For each query you can:

- See how long it took to execute and how many rows were scanned or returned.
- Compare different versions of the same query to understand which one is more efficient.
- Spot potential anti‑patterns early (for example, selecting every column when only a few are needed).
- Use the feedback loop to tighten up your SQL until it is both correct and performant.

### Example Practice Queries

- All flights from JFK to LAX in July, ordered by price:

  ```sql
  SELECT *
  FROM flights
  WHERE origin_airport = 'JFK'
    AND destination_airport = 'LAX'
    AND departure_date BETWEEN '2025-07-01' AND '2025-07-31'
  ORDER BY price ASC;
  ```

- Average price per airline for a given route:

  ```sql
  SELECT airline, AVG(price) AS avg_price
  FROM flights
  WHERE origin_airport = 'SFO'
    AND destination_airport = 'SEA'
  GROUP BY airline
  ORDER BY avg_price;
  ```

- Top 5 most expensive flights per day (window function):

  ```sql
  SELECT *
  FROM (
    SELECT
      flight_id,
      departure_date,
      price,
      ROW_NUMBER() OVER (
        PARTITION BY departure_date
        ORDER BY price DESC
      ) AS price_rank
    FROM flights
  ) ranked
  WHERE price_rank <= 5;
  ```

Adapt these to match your actual schema.

## Roadmap / Ideas

- Query history with diff view between attempts
- Saved workspaces for different learning tracks (e.g. joins, window functions, CTEs)
- Hints and step‑by‑step solutions for challenges
- Performance insights (e.g. row counts, approximate execution time)
- Multi‑database backends (Postgres, MySQL, SQLite)
- User authentication to track long‑term progress

## Contributing

Contributions, ideas, and feedback are welcome.

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/my-idea`
3. Commit your changes: `git commit -m "Add my idea"`
4. Push the branch: `git push origin feature/my-idea`
5. Open a Pull Request

Please keep changes focused and add concise descriptions of what you’re improving.

## License

Add your preferred license here (e.g. MIT, Apache‑2.0) and include the corresponding LICENSE file in the repo.

