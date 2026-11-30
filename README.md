# Hot Hand or Just Luck?

A personal Data Mining project about my three-point shooting. I will compare my shooting percentage after a make and after a miss, then check whether the difference is unusual when shots are shuffled within each session.

## Data collection

The plan is to record 20 sessions of 50 shots from the same spot. Each row of data/shots_raw.csv records the date (YYYY-MM-DD), session, shot number and result (1 for a make, 0 for a miss). Leave unknown results blank.

## Run the notebook

Open the project folder in VS Code. Install the Python and Jupyter extensions. On macOS, run these commands from the project folder.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Open analysis.ipynb, select the .venv kernel and run the data-loading cell. The CSV initially contains only column headers.
