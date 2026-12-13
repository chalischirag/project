# IMDb | Strategic Entertainment Portfolio Analytics

**Big Data Management and Analytics (BDMA) — Group Project**  
FORE School of Management | Section K

## Executive summary

This project uses historical IMDb title metadata, ratings and votes to support entertainment content acquisition, production and promotional decisions. We use MongoDB Compass for data preparation and aggregation, and MongoDB Atlas Charts for interactive business dashboards.

| Metric | Result |
|---|---:|
| Rated titles analysed | 100,000 |
| Movies | 75,257 |
| TV series | 24,743 |
| Mean IMDb rating | 6.30 |
| Total votes | 312,115,718 |
| Potential hidden gems | 3,104 |
| Dashboards / visuals | 6 / 35 |

## Team members

| Name | Roll number |
|---|---|
| Chirag Chalisgaonkar | 075056 |
| Aryaman Anand | 075014 |
| Anmol | 075009 |
| Vanshika Gupta | 075051 |
| Nikhil Lohni | 075034 |

## Project deliverables

- [Comprehensive project report](09_Report/Project_Report.md)
- [ER diagram and relationship explanation](02_Data_Model/ER_Diagram.md)
- [Detailed business problems and recommendations](07_Business_Analysis/Detailed_Problem_Statements.md)
- [Interactive dashboard links](08_Dashboard/Dashboard_Links.md)
- [Canva presentation link](09_Presentation/Canva_Presentation.md)

## Dataset and methodology

Source: [IMDb non-commercial datasets](https://developer.imdb.com/non-commercial-datasets/). One record represents a rated movie or TV series. A matched reservoir sample of 100,000 titles was selected using seed 42 from title.basics and title.ratings. The original snapshot date is not confirmed; exact resampling requires that snapshot. Raw downloads are linked rather than redistributed. See [source information](01_Data/Documentation/Source_Information.md), [data dictionary](01_Data/Documentation/Data_Dictionary.md) and [raw download links](01_Data/Raw_Data/Download_Links.md).

```mermaid
flowchart LR
 A[title_basics] --> C[imdb_combined]
 B[title_ratings] --> C
 C --> D[imdb_cleaned]
 D --> E[10 chart collections]
 E --> F[6 dashboards]
```

The logical business key is tconst. Both sampled source collections have 100,000 unique IDs and every combined record matches exactly one document in each source. MongoDB _id remains the document identifier. Cleaning standardises numeric types, converts genres to arrays and derives runtime categories without deleting records.

## Business problems, findings and recommendations

| Problem | Evidence | Proposed business action |
|---|---|---|
| [BP01: Genre portfolio](07_Business_Analysis/BP01_Genre_Portfolio/Business_Insights.md) | Documentary mean rating 7.19; Animation 6.69 and 5,279 mean votes | Pilot Biography, History, Sport and Animation acquisitions |
| [BP02: Runtime](07_Business_Analysis/BP02_Runtime_Optimisation/Business_Insights.md) | Movies 121–180 min: rating 6.51; series 40–89 min: 6.78 | Test these runtime bands by genre |
| [BP03: Market trends](07_Business_Analysis/BP03_Market_Trends/Business_Insights.md) | Animation +17.34%, Crime +15.12% in release-cohort counts | Pilot emerging categories while monitoring satisfaction |
| [BP04: Content format](07_Business_Analysis/BP04_Content_Format/Business_Insights.md) | Movie rating 6.14 vs series 6.77; high-rated shares 8.58% vs 20.18% | Maintain both formats; test series in Horror, Sci-Fi, Thriller and Adventure |
| [BP05: Audience engagement](07_Business_Analysis/BP05_Audience_Engagement/Business_Insights.md) | 3,104 potential hidden gems; Documentary contributes 1,062 | Test curated discovery campaigns |
| [BP06: Shared strategy](07_Business_Analysis/BP06_Shared_Business_Strategy/Business_Insights.md) | Recent Drama movies 121–180 min: median votes 507; Drama series 40–89 min: 343 | Pilot promising combinations and measure actual viewing, retention and cost |

These are exploratory recommendations, not proven intervention outcomes.

## Data quality and validation

| Check | Result |
|---|---|
| Source and combined relationship | 100,000 exact one-to-one matches |
| Duplicate title IDs | 0 |
| Invalid IDs, ratings, votes, adult flags and runtimes under tested rules | 0 |
| Missing runtime / genres / start year | 18,133 / 3,410 / 14 |
| Extended runtime above 300 minutes | 163 retained |
| Records retained after cleaning | 100,000 |
| Cleaned records unmatched to combined source | 0 |
| Complete analytical fields | 80,095 titles (80.10%) |

See [initial validation](04_Data_Validation), [cleaning log](05_Data_Cleaning/Cleaning_Log.md) and [post-cleaning validation](06_Post_Cleaning_Validation). Queries and actual JSON outputs document checks before and after cleaning.

## Repository guide

| Folder | Contents |
|---|---|
| [01_Data](01_Data) | Source links, sampled data, combined and cleaned data folders, documentation |
| [02_Data_Model](02_Data_Model) | ER diagram and relationship model |
| [03_Data_Combination](03_Data_Combination) | Join pipeline |
| [04_Data_Validation](04_Data_Validation) | Initial validation queries, outputs and log |
| [05_Data_Cleaning](05_Data_Cleaning) | Cleaning pipeline and log |
| [06_Post_Cleaning_Validation](06_Post_Cleaning_Validation) | Post-cleaning checks and outputs |
| [07_Business_Analysis](07_Business_Analysis) | Six business analyses, findings and recommendations |
| [08_Dashboard](08_Dashboard) | Dashboard links, chart collection creation queries and actual outputs |
| [09_Report](09_Report) | Comprehensive report |
| [09_Presentation](09_Presentation) | Editable presentation link |

## Reproduce using MongoDB Compass

1. Obtain the sampled JSON files from the data folder or prepare a matched sample from the official source.
2. Create database IMDb_BDMA and import the sampled files into title_basics and title_ratings.
3. Open Aggregations in title_basics, switch to Text View and run [Join_Titles.json](03_Data_Combination/Queries/Join_Titles.json).
4. Run initial validation pipelines against the relevant collections; source uniqueness checks V07 and V08 target title_basics and title_ratings respectively, other initial checks target imdb_combined.
5. Run [C01_Clean_Data.json](05_Data_Cleaning/Queries/C01_Clean_Data.json) on imdb_combined.
6. Run post-cleaning validation on imdb_cleaned and compare actual outputs.
7. Run the [chart collection pipelines](08_Dashboard/Collection_Creation_Queries) on imdb_cleaned and connect the resulting collections to Atlas Charts.
8. Review the business analysis folders and dashboard links.

**Caution:** pipelines containing $out replace the destination collection. Use a separate database when testing. Business portfolio summary queries operate on the corresponding chart collections.

## Limitations and submission notes

IMDb votes are an engagement proxy, not actual viewing or revenue. Genres overlap, older titles may accumulate more votes, and runtime coverage differs between movies and series. Release-cohort counts are not demand forecasts. Extreme runtimes and future years have not all been independently verified. The analysis is observational and cannot establish causality or profitability.

The team reports uploading combined and cleaned ZIP archives; exact archive contents have not been independently verified. The Markdown report and Canva link are included; binary Word and PowerPoint uploads, screenshot/configuration documentation and remaining individual query evidence have not been confirmed complete. Dashboard link-to-title mapping and individual member allocation remain unconfirmed.

## Conclusion

Use a balanced content portfolio, selective genre and runtime pilots, and targeted discovery campaigns. Validate proposed actions with actual audience behaviour and commercial metrics before scaling.
