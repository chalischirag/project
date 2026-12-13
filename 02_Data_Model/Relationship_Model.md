# Relationship model

Database: `IMDb_BDMA`.

`title_basics.tconst` → `title_ratings.tconst`: intended one-to-one relationship within the matched sample. Both collections contain the same sampled title identifiers by design. Final reverse reconciliation evidence remains pending.

`imdb_combined` materializes the join using `$lookup` and `$unwind`. `imdb_cleaned` preserves the combined records and normalizes types, embeds genres as an array and adds runtimeCategory. Chart-ready collections contain aggregated analytical observations rather than title-level records.
