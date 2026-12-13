# Cleaning log

Source: imdb_combined. Destination: imdb_cleaned. Run C01 in Compass Text View on the source collection. $out replaces the destination only.

- Converted year, runtime and adult indicator strings to integers, preserving nulls.
- Converted ratings to double (10,285 previously integer ratings).
- Split 96,590 genre strings into arrays; retained 3,410 null genres.
- Added runtimeCategory for all 100,000 titles.
- Retained all 100,000 records; no imputation or deletion.
- Flagged 163 extended runtimes and 17 future end-year records (2027) for cautious interpretation; not independently verified.
- Post-cleaning source reconciliation matched 100,000 documents with zero differences across 11 checked fields after expected transformations.
