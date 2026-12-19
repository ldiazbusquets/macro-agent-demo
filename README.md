# Archway Program: public demo

A static demo of the Archway Program, an AI-agent program built for the Archway Investment Fund at Bryant
University as a FIN 414 capstone (Fall 2026). The real program runs nightly on one Windows PC: nine agents pull macro data from the
FRED API, check it, build PowerPoint reports, and publish a status page.

**Every number on this site is invented.** To publish it without exposing the fund's data, the real agent code
was run against a simulated data feed (seeded random walks shaped like each series), and the portfolio is a
sample one with invented holdings and weights. Nothing on the page updates or runs.

## What's on the page

| Tab | What it shows |
| --- | --- |
| Portfolio | Equity holdings re-priced at "live" prices, sector weights vs. the S&P 500, policy-limit checks, and fixed income |
| Agent Status | One card per agent: last run, health (healthy / review / failed / overdue), headline values, 14-run history |
| Reports | Two-plus weeks of weekly and new-release decks, as PDF and PowerPoint |
| Design Documents | The design document behind each agent: data source and series IDs, schedule, calculations, failure handling, tests |

## The agents

Treasury yields, Fed policy and PCE, credit spreads, CPI inflation, real GDP, jobs, consumer sentiment,
an earnings calendar for held stocks, plus a weekly summary deck and a portfolio deck.

Each agent: retrieve data, validate it (blanks, outliers, revisions, duplicate dates), update a master store,
compute the fund's existing calculations, write an Excel workbook and a status file, and build a report on
release days or every Wednesday. A failed request never overwrites the last good data. One planned outage
(Credit Spreads, Dec 10) is in the demo history to show this.

## Built with

Python (pandas, openpyxl, python-pptx, matplotlib), FRED API, Windows Task Scheduler, a standard-library
status server, and plain HTML/JS. Built with Claude Code.

## Authors

Luis Diaz Busquets and Christopher DeVito. Faculty advisor: Prof. Huan Kuang.
