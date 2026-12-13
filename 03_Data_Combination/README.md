# Data combination

In MongoDB Compass, open IMDb_BDMA.title_basics → Aggregations → Text View. Paste Queries/Join_Titles.json and run. The final $out stage replaces imdb_combined; run only when intended. The combined collection was verified to contain 100,000 documents. Source-level reverse reconciliation is pending.


## Verified validation evidence
Both source collections contain 100,000 records and 100,000 unique tconst values. All 100,000 combined records match exactly one document in each source. Before and after cleaning, the tested domain rules found zero invalid IDs, ratings, votes, adult flags, runtimes, years below 1870 or end years before start years. All 100,000 cleaned records match one combined document by _id. Coverage remains 67,366 movies (89.51%) and 12,729 series (51.44%). Extended runtimes (163) and missing runtimes (18,133) are retained. The query and output files in 04_Data_Validation and 06_Post_Cleaning_Validation provide live execution evidence. Upper year plausibility and external verification of extreme runtimes are not established by these checks.
