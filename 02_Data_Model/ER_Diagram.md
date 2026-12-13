# Logical ER diagram and relationship model

```mermaid
erDiagram
 TITLE_BASICS ||--|| TITLE_RATINGS : "matches on tconst (intended)"
 TITLE_BASICS {
 string tconst UK
 string titleType
 string primaryTitle
 string originalTitle
 string isAdult
 string startYear
 string endYear
 string runtimeMinutes
 string genres
 }
 TITLE_RATINGS {
 string tconst UK
 double averageRating
 int numVotes
 }
```

MongoDB uses `_id` as its document identifier. `tconst` is the logical unique business key, not a declared relational primary key. The intended sampled relationship is one-to-one because sampling uses matched title IDs; source uniqueness and exact one-to-one matches have been verified.

```mermaid
flowchart TD
 A[title_basics] --> C[imdb_combined]
 B[title_ratings] --> C
 C -->|Type standardisation and runtime categorisation| D[imdb_cleaned]
 D --> E[10 aggregate chart collections]
 E --> F[6 dashboards]
```

The source collections remain separate; `$lookup` matches on tconst, `$unwind` flattens ratings and `$out` materialises the combined collection. The cleaned collection embeds rating attributes and genre arrays for convenient analytics. The combined and cleaned collections each contain 100,000 documents. Materialised derivatives are transformation stages, not independent business entities.


## Verified validation evidence
Both source collections contain 100,000 records and 100,000 unique tconst values. All 100,000 combined records match exactly one document in each source. Before and after cleaning, the tested domain rules found zero invalid IDs, ratings, votes, adult flags, runtimes, years below 1870 or end years before start years. All 100,000 cleaned records match one combined document by _id. Coverage remains 67,366 movies (89.51%) and 12,729 series (51.44%). Extended runtimes (163) and missing runtimes (18,133) are retained. The query and output files in 04_Data_Validation and 06_Post_Cleaning_Validation provide live execution evidence. Upper year plausibility and external verification of extreme runtimes are not established by these checks.
