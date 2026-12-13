# IMDb Strategic Entertainment Portfolio Analytics

## Executive summary
The project analyses 100,000 rated movies and TV series using MongoDB Compass and Atlas Charts. The sample contains 75,257 movies and 24,743 series, with mean rating 6.30 and 312,115,718 votes. Six dashboards and 35 visuals support exploratory content acquisition, production and promotion decisions.

## Team
Section K: Chirag Chalisgaonkar (075056), Aryaman Anand (075014), Anmol (075009), Vanshika Gupta (075051), Nikhil Lohni (075034). Individual problem allocation is pending confirmation.

## Source and scope
Official IMDb non-commercial datasets: https://datasets.imdbws.com/. One observation is one rated movie or TV series. Matched titles were reservoir sampled with seed 42. Snapshot date is not confirmed. The team confirms permission; scope has not been independently verified. See [data documentation](../01_Data/Documentation/Source_Information.md) and [dictionary](../01_Data/Documentation/Data_Dictionary.md).

## Database design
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

## Combination and cleaning
Join on tconst using lookup and unwind; materialise imdb_combined. Convert years, runtime and adult flag to integers, ratings to doubles and genre strings to arrays. Derive runtimeCategory. Preserve nulls and all 100,000 records. See [cleaning log](../05_Data_Cleaning/Cleaning_Log.md).

## Validation and fitness
No duplicate tconst in combined or cleaned data. Missing runtime: 18,133; genres: 3,410; start year: 14; end year: 87,537 (often not applicable to movies). Complete analytical coverage: 80,095 titles. Extended runtimes above 300 minutes: 163, retained and flagged rather than deleted. Post-cleaning checks found no invalid ratings, votes, adult flags, runtimes or year ordering under the tested rules. Both source collections have 100,000 unique IDs and all 100,000 combined titles match exactly one document in each source. See [validation](../04_Data_Validation/Validation_Log.md) and [post-cleaning evidence](../06_Post_Cleaning_Validation/README.md).

## Genre portfolio optimisation

### Business problem
An entertainment company needs to identify genres with strong audience satisfaction and engagement to guide acquisition and portfolio decisions.

### Objective and methodology
Compare genre representation, mean rating, mean votes and vote-weighted rating.

### Evidence and interpretation
Drama has 40,749 titles; Documentary averages 7.19; Animation averages 6.69 and 5,279 votes. Biography, History, Sport and Animation meet the exploratory screen of 500–10,000 titles, rating ≥6.5 and mean votes ≥3,000.

### Business recommendations
Maintain Drama as a core category; pilot acquisitions in the four screened genres and test Documentary discovery campaigns. Track subsequent engagement and satisfaction.

### Limitations
Genres overlap; mean votes are skewed and the screening thresholds are exploratory.

## Content runtime optimisation

### Business problem
A production company wants to understand how content duration relates to audience satisfaction and engagement to inform runtime decisions.

### Objective and methodology
Compare runtime bands separately for movies and TV series using counts, ratings and mean and median votes.

### Evidence and interpretation
Movies of 121–180 minutes average 6.51 and 14,665 votes (6,940 titles); TV series of 40–89 minutes average 6.78 and 4,211 votes (5,471 titles).

### Business recommendations
Use these bands as starting points for production pilots, not mandatory lengths; evaluate genre-specific alternatives.

### Limitations
Runtime missing for 6,381 movies and 11,752 series; series runtime semantics may vary. Association is not causation.

## Changing entertainment market trends

### Business problem
An entertainment company needs to understand historical changes in content availability and audience feedback to identify emerging opportunities.

### Objective and methodology
Compare annual release cohorts and genre counts in 2016–2020 versus 2021–2025; examine genre share and recent ratings.

### Evidence and interpretation
Animation grew 17.34%, Crime 15.12%, Drama 8.93% and Romance 8.68%; all four increased sample share. Western grew 73.53% but from only 34 to 59 titles.

### Business recommendations
Pilot Animation and Crime acquisitions; maintain Drama and Romance coverage. Monitor genre share and ratings before scaling.

### Limitations
Release counts represent rated sample availability, not demand; current ratings are not historical rating snapshots.

## Movies versus TV series portfolio strategy

### Business problem
An entertainment company needs to evaluate relative audience performance of movies and TV series to determine an appropriate portfolio balance.

### Objective and methodology
Compare title counts, mean ratings, mean and median votes, high-rated share and genre-level format differences.

### Evidence and interpretation
Movies: 75,257 titles, rating 6.14, mean votes 3,630, high-rated share 8.58%. Series: 24,743 titles, rating 6.77, mean votes 1,575, high-rated share 20.18%. Horror series exceed movie ratings by 1.83 points.

### Business recommendations
Maintain both formats; test series in Horror, Sci-Fi, Thriller and Adventure while retaining movies for engagement. Measure actual viewing and retention before allocating budgets.

### Limitations
Votes are not viewership; format and genre differences do not establish causality.

## Audience engagement and content satisfaction

### Business problem
An entertainment company wants to distinguish popular content from highly rated but overlooked titles to improve discovery and promotion.

### Objective and methodology
Segment titles by ratings and vote thresholds; compare hidden-gem prevalence and quality concerns by genre and format.

### Evidence and interpretation
3,104 potential hidden gems (rating ≥8, votes 20–55); 743 star titles (rating ≥8, votes ≥1,581); 2,804 quality concerns (rating <6, votes ≥1,581). Documentary has 1,062 hidden gems, 7.01% of its titles.

### Business recommendations
Pilot curated Documentary and other high-hidden-gem-share campaigns; test incremental discovery with controlled promotion. Review highly voted low-rated titles before further promotion.

### Limitations
Thresholds are exploratory; low votes may reflect age, availability or niche appeal rather than poor discovery.

## Integrated entertainment portfolio strategy

### Business problem
How can an entertainment company leverage historical IMDb content data, genre characteristics, runtime, release trends, content formats and audience feedback to develop a data-driven content portfolio strategy that improves audience satisfaction and engagement?

### Objective and methodology
Combine recent genre-format-runtime groups (2021–2025, runtime 1–300 minutes, at least 100 titles, mean rating ≥6.5) and rank by approximate median votes.

### Evidence and interpretation
Drama movies of 121–180 minutes: 782 titles, rating 6.61, median votes 507. Drama series of 40–89 minutes: 526 titles, rating 6.91, median votes 343. Crime and Romance series in that band also qualify.

### Business recommendations
Run a phased acquisition and production pilot across these combinations; pair with hidden-gem promotion, then evaluate actual completion, retention and acquisition cost before scaling.

### Limitations
No cost, revenue or actual viewing data; recommendations are hypotheses for testing, not an optimal investment allocation.

## Dashboard implementation
Ten materialised aggregate collections (216 documents) support six dashboards. [Creation queries](../08_Dashboard/Collection_Creation_Queries), [actual outputs](../08_Dashboard/Collection_Outputs), [dashboard links](../08_Dashboard/Dashboard_Links.md). Screenshot upload and link-name mapping remain pending.

## Implementation priorities
First test curated hidden-gem campaigns; next pilot promising genre-format-runtime combinations; then evaluate actual viewing, retention and costs before scaling. These are proposed business actions, not measured intervention outcomes.

## Conclusion
A balanced portfolio combining movie engagement, series satisfaction, selective genre growth and targeted discovery is a reasonable hypothesis to test. IMDb ratings and votes cannot establish revenue, profitability or causality.

## Reproduction
Use the supplied sampled files or official source downloads, import title_basics and title_ratings into IMDb_BDMA, execute the join and cleaning pipelines in Compass Text View, run validation and business analysis queries, and create the ten chart collections. `$out` replaces destination collections. Combined and cleaned ZIP uploads are reported by the team but filenames and contents remain unverified. Exact resampling requires the original snapshot.


## Verified validation evidence
Both source collections contain 100,000 records and 100,000 unique tconst values. All 100,000 combined records match exactly one document in each source. Before and after cleaning, the tested domain rules found zero invalid IDs, ratings, votes, adult flags, runtimes, years below 1870 or end years before start years. All 100,000 cleaned records match one combined document by _id. Coverage remains 67,366 movies (89.51%) and 12,729 series (51.44%). Extended runtimes (163) and missing runtimes (18,133) are retained. The query and output files in 04_Data_Validation and 06_Post_Cleaning_Validation provide live execution evidence. Upper year plausibility and external verification of extreme runtimes are not established by these checks.
