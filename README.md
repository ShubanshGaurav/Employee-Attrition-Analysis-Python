# Employee attrition analysis with Python

**Shubansh Gaurav · Edufyi Tech Solutions**  
[Explore the notebook](HR_Analytics.ipynb) · [Download the HTML report](HR_Analytics.html) · [View the dataset](Data%20set.csv)

How much does the reported attrition rate depend on the way we handle duplicate rows? In this dataset, removing 3,008 identical records lowered the share flagged as serving notice by **7.2 percentage points**.

| Sample | Records | Serving notice | Share |
| --- | ---: | ---: | ---: |
| As received | 14,999 | 3,571 | 23.81% |
| After removing exact duplicates | 11,991 | 1,991 | 16.60% |

There are no employee IDs, so two identical records could describe different people. I kept both estimates to show the impact of this choice. The flag records notice-period status at one point in time. It cannot measure annual turnover.

![Notice-period rates in low, medium and high salary bands](salary-bands.svg)

## What stood out

- **Salary bands.** Among the cleaned records, 1,174 of 5,740 in the low band were serving notice, compared with 48 of 990 in the high band.
- **Workload.** The share was 29.25% above 250 monthly hours and 8.26% at 151–200 hours.
- **Satisfaction.** Average satisfaction was 0.440 among records flagged as serving notice and 0.667 among the rest.

I would check whether the workload gap persists within the same department and tenure group before recommending a staffing change. A malformed department label also needs confirmation from the data owner. The notebook preserves that label.

## Run the analysis

Download or clone this repository. From its directory, run the following commands in a Python environment.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab HR_Analytics.ipynb
```

Keep `Data set.csv` beside the notebook. Run the cells in order to reproduce the audit, correlation heatmap, group comparisons and final reconciliation checks. To read the results without Python, download the HTML file and open it in a browser.

The training data contains ten fields, including department, tenure and salary bands. It contains no names, email addresses, dates of birth, employee IDs or individual pay amounts. All conclusions describe groups.
