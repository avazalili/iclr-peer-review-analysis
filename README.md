# Peer Review and Citation Impact Analysis of ICLR Submissions (PySpark)

Big data analytics project using PySpark DataFrames in Databricks to analyse ICLR conference submissions and link them to OpenAlex citation data.

## Objective
Investigate submission decisions, reviewer scores, keyword trends and citation impact, from the perspective of a conference organiser such as ICLR.

## Datasets
- ICLR submissions and reviews (parquet)
- OpenAlex publication metadata (JSON)

See `data/README.md` for details. Data files are not included in this repository.

## Analysis
1. Decision categories: 11,349 accepted, 17,290 rejected, 7,594 withdrawn
2. Accepted papers with at least one reviewer score below 5: 1,596
3. Top 10 papers by mean reviewer score
4. Fastest-growing keyword between consecutive years: `llm` (4 mentions in 2023, 76 in 2024)
5. Matching ICLR papers to OpenAlex records by title, counted per year
6. Papers with mean reviewer score below 5 but in the top 5% of citation impact: 13
7. Extension: reviewer disagreement (score spread) and long-term citation impact

## Techniques
Spark DataFrame filtering, grouping, aggregation, joins, array functions (`array_min`, `explode`), conditional logic with `when()`.

## Repository Contents
- `report/`: full written report (3,195 words)
- `notebooks/`: Databricks notebook (`.ipynb`) and rendered HTML export
- `data/`: dataset sources (files not included)

## How to Run
1. Import `notebooks/IJC427_Assignment.ipynb` into Databricks
2. Upload the datasets and update the file paths in the first cells
3. Run all cells (serverless compute was used)

## Tools
Python, PySpark, Databricks