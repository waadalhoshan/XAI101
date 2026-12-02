# Explainable AI (XAI) — Undergraduate Practical Lab

Learn how to explain a Random Forest classifier using Pearson correlation, built-in feature importance, SHAP and LIME. No real student data is used.

## Start here (students)

1. Open [Google Colab](https://colab.research.google.com/).
2. Choose **File → Open notebook → GitHub** (or select the GitHub tab in the opening dialog).
3. Paste the URL of this repository and select `XAI_Random_Forest_SHAP_LIME.ipynb`.
4. If you want to save your work, select **File → Save a copy in Drive**.
5. Select **Runtime → Run all**, or run each cell in order with Shift+Enter.
6. When Section 2 asks for the GitHub repository URL, paste the same repository URL and press Enter. The notebook downloads the CSV automatically. You do not need to upload it manually.
7. Read each explanation and answer the exercises in Section 10.

No GPU is required. A standard CPU runtime is sufficient. You need internet access for the dataset and library installation.

## Files

| File | Purpose |
|---|---|
| [XAI_Random_Forest_SHAP_LIME.ipynb](XAI_Random_Forest_SHAP_LIME.ipynb) | Main practical notebook, including code, explanations and exercises |
| [student_performance.csv](student_performance.csv) | 1,000 fictional student records |
| README.md | Instructions and overview |

## What you will learn

| Method | Main question |
|---|---|
| Pearson correlation | Which features have the strongest linear association with the actual target? |
| Random Forest MDI | Which features contribute most to reducing impurity in the forest? |
| SHAP | How does each feature contribute to a model prediction relative to its baseline? |
| LIME | How can a simple local surrogate approximate the model near one student? |

The lab trains one Random Forest, evaluates its predictions, compares global rankings, and explains the same individual students using SHAP and LIME. Correlation is a data-level measure, not a model explanation. None of these methods proves causation.

## Dataset dictionary

| Column | Meaning |
|---|---|
| Student_ID | Arbitrary identifier, deliberately retained as a negative control |
| Study_Hours | Daily study hours |
| Attendance | Attendance percentage |
| Previous_Grade | Previous exam score |
| Sleep_Hours | Daily sleeping hours |
| Social_Media_Hours | Daily social media hours |
| Practice_Exams | Number of practice exams |
| Passed | Target: 0 = fail, 1 = pass |

The data is synthetic and is not appropriate for making decisions about real students.

## Instructor: publish this repository

1. Extract the ZIP file.
2. On [GitHub](https://github.com/new), create a public repository (suggested name: `xai-student-lab`). Use the `main` branch.
3. Select **Add file → Upload files** (or the upload link in an empty repository).
4. Upload the three files **from inside** the extracted `xai-student-lab` folder directly to the repository root, not the ZIP or enclosing folder.
5. Commit the files. Check that the notebook, CSV and README appear at the root.
6. Share the repository URL with students. The notebook prompts for that URL, so no source-code edits are required.

Optional: set `GITHUB_REPO` in Section 2 to your actual repository URL and commit the updated notebook. Students will then load data without entering a URL. If your default branch is not `main`, update `BRANCH` in the same cell.

Optional one-click Colab link: after publishing, replace OWNER and REPO in this URL with your actual GitHub username and repository name:

```text
https://colab.research.google.com/github/OWNER/REPO/blob/main/XAI_Random_Forest_SHAP_LIME.ipynb
```

## Troubleshooting

- **404 or CSV loading error:** verify the repository is public, the branch is correct and the CSV filename is exactly `student_performance.csv` at the root.
- **Missing SHAP or LIME:** run the installation cell first. If Colab requests a restart, restart the runtime and rerun the cells.
- **NameError:** run earlier cells in order.
- **Different LIME results:** the lab fixes random seeds, but package versions and sampling can influence results. Compare qualitative patterns and local fidelity rather than expecting identical coefficients everywhere.

## Further reading

- [scikit-learn Random Forest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
- [SHAP documentation](https://shap.readthedocs.io/)
- [LIME project](https://github.com/marcotcr/lime)
