# Purchase-to-Pay Process Mining — BPI Challenge 2019

Process mining and conformance analysis of the purchase order handling
process at a large European manufacturer, using a publicly available
real-world event log of approximately 1.6 million events.

**Status:** work in progress. Started July 2026.

## The question

The process owner who released this data had compliance questions: is the
purchase-to-pay process being followed as designed, and where is it not?
This project answers that with evidence — discovering the process as it
actually runs, testing it against the matching rules the system's own
configuration implies, and quantifying what the deviations are worth.

## The data

BPI Challenge 2019 — purchase order handling across roughly 60 subsidiaries
of a multinational operating from the Netherlands in coatings and paints.
The company is anonymised in the source data.

The raw log is **not** included in this repository. Download it from the
source below and place it in a local `data/` folder.

van Dongen, Boudewijn (2019): *BPI Challenge 2019*. Version 1.
4TU.ResearchData. dataset.
https://doi.org/10.4121/uuid:d06aff4b-79f0-45e6-8ec8-e19730c248f1

## Repository structure

notebooks/ loading and validation, process discovery,
conformance checking, analysis and charts
sql/ the query pack, written for DuckDB
outputs/ exported diagrams, BPMN files, dashboard
data/ not tracked — download the log from 4TU

## Tools

Python (pandas, PM4Py), DuckDB, bpmn.io, Power BI, Excel.

## Reproducing this

1. Download the CSV event log from the 4TU link above
2. Place it in `data/`
3. `pip install -r requirements.txt`
4. Run the notebooks in numbered order

## Author

Sirine Ben Dhiab — engineering graduate working toward business analysis
and functional consulting. [LinkedIn](#www.linkedin.com/in/sirinebendhiab)
