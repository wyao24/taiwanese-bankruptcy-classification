# Inventory

## Important Files Found

- `notebooks/taiwanese_bankruptcy_prediction.ipynb`: main analysis notebook
- `data/data.csv`: extracted dataset used by the notebook
- `reports/ML Classification - Taiwanese Bankruptcy Prediction (MATH 156).pdf`: main report PDF
- `docs/ML Classification - Taiwanese Bankruptcy Prediction (MATH 156).pptx`: project slide deck
- `archive/taiwanese+bankruptcy+prediction.zip`: original dataset archive

## Files Moved

- `project.ipynb` -> `notebooks/taiwanese_bankruptcy_prediction.ipynb`
- `ML Classification - Taiwanese Bankruptcy Prediction (MATH 156).pdf` -> `reports/ML Classification - Taiwanese Bankruptcy Prediction (MATH 156).pdf`
- `ML Classification - Taiwanese Bankruptcy Prediction (MATH 156).pptx` -> `docs/ML Classification - Taiwanese Bankruptcy Prediction (MATH 156).pptx`
- `Project Code 1.pdf` -> `archive/Project Code 1.pdf`
- `Project Code (Random Forest).pdf` -> `archive/Project Code (Random Forest).pdf`
- `taiwanese+bankruptcy+prediction.zip` -> `archive/taiwanese+bankruptcy+prediction.zip`

## Files Left Ambiguous

- `archive/Project Code 1.pdf`: appears to be a code export or supporting deliverable rather than canonical source
- `archive/Project Code (Random Forest).pdf`: appears to be a code export or alternate model-specific deliverable rather than canonical source

## Files That May Be Duplicates Or Redundant

- `archive/Project Code 1.pdf` and `archive/Project Code (Random Forest).pdf` may overlap with the notebook or with each other, but they were preserved because the redundancy is not certain from filenames alone
- `archive/taiwanese+bankruptcy+prediction.zip` duplicates the extracted dataset now present at `data/data.csv`, but was retained as the original source artifact

## Recommended Next Cleanup Steps

- Review the archived PDFs and determine whether one should be documented as a supplementary appendix or removed later
- Add a short results summary and package requirements
- Normalize notebook section headings and markdown cells for readability
- Decide whether to track the full dataset in Git long term or replace it with a download instruction if repository size becomes a concern
