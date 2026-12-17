# Lab Assignment 2 – Supervised Learning: Predicting SLA Breaches

## Files
- `RaviPrakash_LabAssignment2.ipynb` – complete Jupyter Notebook.
- `eoffice_logs.csv` – synthetic dataset used by the notebook.
- `requirements.txt` – Python dependencies.
- `.gitignore` – excludes local Jupyter and Python cache files.

## Run locally
1. Install Python 3.10 or later.
2. Open a terminal in this folder.
3. Create and activate a virtual environment (recommended):
   - Windows: `py -m venv .venv` then `.venv\\Scripts\\activate`
   - macOS/Linux: `python3 -m venv .venv` then `source .venv/bin/activate`
4. Install dependencies: `python -m pip install -r requirements.txt`
5. Start Jupyter: `jupyter notebook`
6. Open `RaviPrakash_LabAssignment2.ipynb` and choose **Run All**.

## Dataset description
The CSV contains 250 synthetic practice records and these fields:
- `file_type`: category of file
- `priority`: priority level
- `originating_department`: department that originated the file
- `days_pending`: number of days the file has been pending
- `inter_dept_hops`: number of inter-department transfers
- `document_complete`: 1 if complete, otherwise 0
- `sla_days`: SLA threshold in days
- `sla_breached`: target label (1 = breached, 0 = not breached)

**Important:** This is synthetic practice data, not actual government e-Office data. The target is defined as `days_pending > sla_days`, so models that use those columns can learn the rule directly and may score very highly. This is a supervised-learning demonstration, not a validated operational forecasting model.

## Git upload
From the parent directory of `LabAssignment2`:
```bash
git add LabAssignment2
git commit -m "Add Lab Assignment 2 - SLA breach prediction"
git push
```
