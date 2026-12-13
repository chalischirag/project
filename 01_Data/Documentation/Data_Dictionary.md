# Data dictionary

| Field | Cleaned type | Meaning |
|---|---|---|
| _id | ObjectId | MongoDB document identifier |
| tconst | string | Unique IMDb title identifier |
| titleType | string | movie or tvSeries |
| primaryTitle | string | Primary title |
| originalTitle | string | Original title |
| isAdult | int | 0 or 1 adult-content indicator |
| startYear | int or null | Release/start year |
| endYear | int or null | End year where supplied; null does not prove ongoing status |
| runtimeMinutes | int or null | IMDb reported runtime in minutes |
| genres | array of strings or null | Genre labels; multiple labels possible |
| averageRating | double | IMDb rating on 1–10 scale |
| numVotes | int | Number of IMDb votes |
| runtimeCategory | string | Derived runtime band; Unknown for missing runtime |

Missing values remain null rather than being imputed. Runtime bands: under 40, 40–89, 90–120, 121–180, 181–300, extended above 300, Unknown.
