# Torodo Data Science Internship

Jupyter notebooks by Lilit Karapetyan for the Torodo by Workora Data Science Internship.

| Task | Notebook | Data and status |
| --- | --- | --- |
| 1 | — | Notebook or task details pending. |
| 2 | [Control Charts for Solar Plant Output](task-02-control-charts.ipynb) | [Synthetic CSVs](task-02-data.zip) included. |
| 3 | [Survey Weighting by Raking](task-03-survey-weighting.ipynb) | Draft with saved unweighted output. Requires `survey_responses.csv` and `customer_register_margins.csv`. |
| 4 | [Difference-in-Differences Programme Evaluation](task-04-difference-in-differences.ipynb) | [Synthetic CSVs](task-04-data.zip) included. |
| 5 | [Randomised Experiment Analysis](task-05-randomised-experiment.ipynb) | Saved outputs included. Rerunning requires the Torodo Task 5 ZIP containing `bills.csv`, `customers.csv`, and `villages.csv`. |
| 6 | [Urgent-Message Text Classifier](task-06-urgent-message-classifier.ipynb) | [Synthetic CSVs](task-06-data.zip) included. |

## Run locally

From this directory, install the Python dependencies and open the notebooks.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Keep the dataset ZIPs alongside the notebooks. For Task 5, place the original kit in this directory as `torodo-data-science-task-5.zip`. For Task 3, place the two CSVs in this directory and verify the customer-register margins before reporting a weighted estimate.

The included CSVs come from Torodo's synthetic training kits for a fictional solar mini-grid operator. The notebook analyses are Lilit Karapetyan's internship work.
