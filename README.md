# Movie Data Pipeline

End-to-end ETL pipeline that ingests movie and rating CSVs, enriches them via the OMDb API with a cache layer to avoid redundant calls, and loads a normalized SQLite database for analytics.

**Stack:** Python · Pandas · SQLAlchemy · SQLite · REST APIs

## Highlights
- Idempotent, cache-aware enrichment (omdb_cache.csv) reducing redundant API calls
- Normalized schema: movies, genres, movie-genres, ratings
- Analytics SQL: top-rated movies, highest-rated genres, most prolific directors, year-wise ratings

## Run it
```bash
cd updated_project
cp .env.example .env   # add your OMDb API key
pip install pandas sqlalchemy requests python-dotenv
python etl.py
```
See [updated_project/README.md](updated_project/README.md) for full details.
