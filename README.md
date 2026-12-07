# Wake County Restaurant Safety Dashboard

**Question:** How safe are Wake County restaurants, and where are the problems?

**Live dashboard:** https://luxury-jalebi-562a4d.netlify.app

An interactive dashboard built from Wake County public health inspection data (about 81,500 inspections and 255,000 violation records, 2012 to September 2026). The whole project, from data cleaning to every chart, was done in a Jupyter Notebook.

## Tools
Python, pandas, Plotly (Express and Graph Objects), matplotlib, Jupyter Notebook, Netlify (hosting)

## What I did
- Loaded and inspected three datasets: restaurants, inspections, violations
- Cleaned the data: converted dates, standardized city names, removed duplicates, handled invalid scores
- Merged the datasets on the facility ID (HSISID)
- Normalized inconsistent text, such as the same violation worded two ways
- Compared scores by year, city, facility type, and violation severity
- Built five interactive charts, including a dropdown filter, and exported them as one HTML page

## Key findings
- Average scores have risen since 2019.
- City explains less than 1 point of difference in scores.
- Facility type matters more: regular restaurants score about 2.5 points below school lunch programs.
- The most common violations are about cleanliness and equipment, not temperatures.
- Core violations are the most frequent but cost the fewest points. Priority violations are rarer but cost the most.

## Data notes
- 19 inspections with a score of 0 were removed as likely data errors.
- About a third of inspections belong to restaurants that are no longer on the county list (likely closed), so the city and facility charts only cover currently listed restaurants.
- Food Stands appear in the restaurant list but have no inspection records.
- The data shows that scores rose, not why.

## Files
- `wake_county_inspections.ipynb`: the full analysis
- `wake_county_dashboard.html`: the finished dashboard

## Data source
Wake County Open Data: Restaurants, Food Inspections, and Food Inspection Violations. [add the link to the page you downloaded them from]
