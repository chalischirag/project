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

MongoDB uses `_id` as its document identifier. `tconst` is the logical unique business key, not a declared relational primary key. The intended sampled relationship is one-to-one because sampling uses matched title IDs; final bidirectional reconciliation evidence is pending.

```mermaid
flowchart TD
 A[title_basics] --> C[imdb_combined]
 B[title_ratings] --> C
 C -->|Type standardisation and runtime categorisation| D[imdb_cleaned]
 D --> E[10 aggregate chart collections]
 E --> F[6 dashboards]
```

The source collections remain separate; `$lookup` matches on tconst, `$unwind` flattens ratings and `$out` materialises the combined collection. The cleaned collection embeds rating attributes and genre arrays for convenient analytics. The combined and cleaned collections each contain 100,000 documents. Materialised derivatives are transformation stages, not independent business entities.
