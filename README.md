# Data Engineering Code Review Exercise

Review `main.py` as though it were a pull request submitted by a colleague.
Write the comments you would leave on the PR and a short overall review.
You do not need to implement fixes or rewrite the code.

This is intended to be a short task. Spend no more than **two hours in total**,
including reading, any setup or checks, and writing your review. Stop at that
point and submit what you have; a thorough review of every detail is not expected,
and anything further that you'd like to include you can bring up in the 
interview instead.

## Context and requirements

The code implements a small, local Python pipeline that loads hourly weather
forecasts into SQLite. Its requirements were:

- Fetch 48 hourly forecasts for London, Paris and Madrid from Open-Meteo,
  using the coordinates in `CITIES`. Request temperature in Celsius, wind speed
  in metres per second and timestamps in UTC.
- Support using `sample-weather.json` instead of the API for a repeatable,
  offline run. The file contains API-shaped responses keyed by city name, with
  48 consecutive hours per city. Input selection can be a simple code setting.
- Calculate a three-hour rolling mean temperature separately for each city,
  in chronological order, using the current and two preceding hours. Leave it
  missing for the first two hours and whenever any of the three temperatures
  is missing. Use only the current input window.
- Preserve missing measurements as missing values.
- Store city details and hourly weather in linked SQLite tables, using
  `sqlite3` and parameterised SQL. Include schema creation.
- Keep one weather row per city and UTC timestamp. Reloading the same input
  must not create duplicates; changed measurements and rolling means must
  replace the existing values. Retain rows outside the incoming window.
  The most recently loaded input wins.
- Display SQL query results for each city's average temperature and five
  windiest hours over that city's input window. Include timestamps and wind
  speeds, with a consistent rule for breaking ties.
- Use an HTTP request timeout and report failures clearly. Stopping with a
  clear error is sufficient.
- Provide automated checks or reproducible manual steps demonstrating a
  correct rolling mean, duplicate-free reloading and updates to an existing
  measurement and its affected rolling means.

This was a small local exercise. Deployment, scheduling, forecast version
history and production resilience were outside scope. No particular
transformation library or code structure was required.

## Your review

Add your comments inline in `main.py`, or write your feedback in a separate
file referencing the relevant functions or line numbers. Either format is fine.

Make your response as close to a real PR review as possible. Comments might
include questions for the author, code smells or maintainability concerns,
a few lines of suggested code, or requests for follow-up work. Use whichever
form best communicates your feedback; you do not need to include every type.
Give enough context for the author to understand your reasoning, and make clear
which changes you would require before merging and which could be optional or
handled later.

Include a short overall review stating whether you would approve the PR or
request changes, and why. State any assumptions and distinguish issues you
verified from concerns you have not checked.

There is no target number of issues to find or comments to write. We are mainly
using your review as a starting point for discussion in the interview, where
we will explore your reasoning, priorities and approach to giving constructive
feedback.

## Supporting files and running

`pyproject.toml` and `uv.lock` define the environment; the project uses Python
3.13 or later.

If you want to run the code, use this command from the project directory with
uv installed:

```bash
uv run --locked python main.py
```

Running the script writes to `weather.sqlite3` in the project directory.
The first environment setup requires internet access.
