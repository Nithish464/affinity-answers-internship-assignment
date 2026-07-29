# Affinity Answers - Full Stack Engineer Internship Assignment

This repository contains my solutions for all three questions in the assignment.

| Folder | Description |
|--------|-------------|
| `q1_scraper/` | Python scraper for mdcomputers.in (`scrape_mdcomputers.py`, README, and sample HTML used for testing) |
| `q2_sql/` | SQL queries for the Rfam database (`queries.sql` and README) |
| `q3_shell/` | Shell script for the S&P 500 dataset (`sp500_by_founding_year.sh`) |

Each folder includes a README explaining the approach and implementation.

## Notes

- **Q1:** I couldn't test the scraper against the live mdcomputers.in website because my current environment couldn't access the site. I verified the parsing logic using a sample HTML file and also included a fallback parser to handle small HTML structure changes.

- **Q2:** I couldn't connect to the public Rfam MySQL server from my current environment. The SQL queries were written based on the official schema and documentation.

- **Q3:** This script was tested successfully against the live S&P 500 CSV file and produces the expected output.