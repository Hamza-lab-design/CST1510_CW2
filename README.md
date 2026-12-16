# CST1510_CW2 — Project, Weeks 8–12

From Week 8 the labs build one project that grows each week. The project code lives at the top of this repository so it runs:

| File | Added in | What it does |
|---|---|---|
| `fetch_data.py` | Week 8 | gets COVID-19 data by country from an API and saves `DATA/raw.csv` |
| `load_data.py` | Week 10 | copies the data and users into the SQLite database (`DATA/app.db`, kept off GitHub) |
| `app_model/` | Week 10 | the package: `db.py`, `schema.py`, `users.py` (register and log in with bcrypt), `records.py` |

Each week also has its own folder:

- `LAB/` — that week's step-by-step lab notebook
- `walkthroughs/` — that week's workshop walkthroughs, one per topic (`W08T01` = Week 8, Topic 1)

| Week | Topic | Folder |
|---|---|---|
| 8 | Get your own data from an API | [Week 8](Week%208) |
| 9 | Register and log in | [Week 9](Week%209) |
| 10 | Move to a database | [Week 10](Week%2010) |

Week 9's `auth.py` was replaced by `app_model/users.py` in Week 10; it is still in the Week 9 commit.

## Run it

```
python3 fetch_data.py
python3 load_data.py
```

Weeks 1–7 are in the [CST1510](https://github.com/Hamza-lab-design/CST1510) repository.
