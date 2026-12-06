# Saudi Pro League Transfers Dashboard (2000/01 – 2023/24)

An interactive Power BI dashboard analyzing 24 seasons of player transfers in the Saudi Professional League: how activity grew, where the money went, and which clubs and positions drive the market.

![Dashboard preview](images/dashboard.png)

**[▶ View the interactive report](LINK-HERE)**
<!-- TODO: paste your Publish-to-web / NovyPro link, or a link to a short screen recording -->

---

## Business Questions

1. How has transfer activity changed across seasons?
2. Which clubs are involved in the biggest deals, and how concentrated is spending?
3. Which players had the highest transfer fees?
4. Which positions are transferred most often?
5. Do transfers happen mostly in the summer or the winter window?

## Dataset

| Item | Details |
|---|---|
| Source | <!-- TODO: where you downloaded the data (site + link) --> |
| Raw rows | 7,858 |
| After cleaning | 5,640 transfers · 2,442 players · 31 clubs · 17 positions |
| Seasons | 2000/01 – 2023/24 |
| Fees | Euros (EUR), disclosed for 238 transfers |

## Tools

- **Power BI Desktop**: data modeling, DAX, visualization
- **Power Query (M)**: data cleaning and transformation
- **Power BI Project (.pbip)**: report and model saved as text files for version control

## Data Cleaning (Power Query)

The raw data needed three fixes before the numbers could be trusted:

| Problem found | Fix |
|---|---|
| Every transfer between two Saudi clubs appears **twice**, once in each club's list (about 1,500 duplicated transfers). | Built a `Transfer Key` from player + season + window + both clubs (club names normalized, e.g. "Al-Hilal SFC" = "Al-Hilal") and counted distinct keys. |
| About 600 rows are not transfers: retirements, career breaks, bans, and moves to youth (U23) teams. | Added an `Is Transfer` flag and excluded these rows from transfer counts. |
| 2024/25 contains only the first 10 transfers of the season. | Excluded the partial season so the trend isn't distorted. |

The file path is stored in a `DataFilePath` parameter, so the report can be refreshed on any machine.

## Data Model & DAX

<!-- TODO (optional): add a screenshot of the Model view as images/data-model.png -->

```DAX
Total Transfers =
CALCULATE (
    DISTINCTCOUNT ( Sheet1[Transfer Key] ),
    Sheet1[Is Transfer] = TRUE ()
)

-- Counts each transfer's fee once, even when both clubs list it
Total Fees (EUR) =
SUMX (
    VALUES ( Sheet1[Transfer Key] ),
    CALCULATE ( MAX ( Sheet1[fee_cleaned] ) )
)

Players = DISTINCTCOUNT ( Sheet1[player_name] )
```

## Key Insights

- **Activity grew fifteenfold**, from 36 transfers in 2000/01 to a peak of 535 in 2019/20.
- **2023/24 changed the market**: that single season accounts for 46% of all disclosed fees (€618M), including the five biggest deals in the dataset, led by Neymar (€90M).
- **Spending is highly concentrated**: deals involving Al-Hilal, Al-Nassr, Al-Ahli or Ittihad make up 85% of all disclosed fees, and Al-Hilal alone is involved in 34%.
- **The summer window dominates**, with 75% of transfers.
- **Most transfers have no disclosed fee.** Only 238 of 5,640 transfers report a fee, so fee figures describe the disclosed market only.

## Dashboard Features

- Filters by season and club
- KPI cards: transfers, clubs, total fees, positions, seasons
- Season-by-season trend line
- Fees by club, top player fees, transfers by position, and summer vs. winter share

## Repository Structure

```
├── SPL.pbip                # Open this file in Power BI Desktop
├── SPL.Report/             # Report pages and visuals
├── SPL.SemanticModel/      # Tables, Power Query steps, DAX measures
├── images/                 # Screenshots used in this README
└── README.md
```

## How to Open

1. Download or clone this repository.
2. Open `SPL.pbip` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. To refresh the data, set the `DataFilePath` parameter (Transform data → Edit parameters) to your copy of the dataset.

---

**Adeeb Alowayyid**, Data Analyst · PL-300 · CDMP · ECBA
📧 Adeeb.Alowayyid@gmail.com · [LinkedIn](LINKEDIN-URL)
