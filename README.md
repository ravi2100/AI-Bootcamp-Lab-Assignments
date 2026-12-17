# Lab Assignment 2 – Supervised Learning: Predicting SLA Breaches

## Files
- `RaviPrakash_LabAssignment2.ipynb` – complete Jupyter Notebook.
- `eoffice_logs.csv` – CSV supplied for this assignment (400 records, 7 columns).
- `requirements.txt` – Python dependencies.
- `.gitignore` – excludes local Python and Jupyter files.

## Dataset fields
`doc_pages`, `attachments`, `inter_dept_hops`, `days_pending`, `officer_workload`, `is_urgent_marked`, and `sla_breached`.

The six columns other than `sla_breached` are used as model input features. The target is binary: 0 = Not Breached, 1 = Breached.

## Run locally
1. Install Python 3.10 or later.
2. Open a terminal in this folder.
3. (Recommended) Create a virtual environment: `py -m venv .venv`
4. Activate it on Windows: `.venv\\Scripts\\activate`
5. Install packages: `python -m pip install -r requirements.txt`
6. Start Jupyter: `jupyter notebook`
7. Open `RaviPrakash_LabAssignment2.ipynb` and select **Run All**.

## Upload to GitHub
From the repository root:
```bash
git add LabAssignment2
git commit -m "Update Lab Assignment 2 with supplied eOffice dataset"
git push origin main
```
