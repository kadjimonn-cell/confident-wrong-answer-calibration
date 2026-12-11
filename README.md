# The Confident Wrong Answer: Why Accuracy Alone Cannot Tell You Whether to Trust an AI Model

**Model calibration | Expected Calibration Error (ECE) | AI trust | AI security | Random Forest | Logistic Regression | Support Vector Machine (SVM) | machine learning | probability calibration | confidently wrong**

**DOI:** [10.5281/zenodo.25096766](https://doi.org/10.5281/zenodo.25096766)

**Zenodo record:** https://zenodo.org/records/25096766

**Colab notebook:** https://colab.research.google.com/drive/1566HcAugFq8qHYnrJ3FdBVFM5TCIp7jZ?usp=sharing

> **Flag:** Open the Colab notebook above to run the calibration experiments, or use `The_Confident_Wrong_Answer.ipynb` in this repository.

## About

Model accuracy alone does not tell you whether to trust an AI model. This paper examines model calibration — whether a model's stated confidence matches how often it is actually right. On the digits dataset, a Random Forest achieved 96.89% accuracy but only 76.21% confidence, with an Expected Calibration Error (ECE) of 0.2107, while Logistic Regression achieved 97.78% accuracy with an ECE of 0.0280. On the breast cancer dataset, ECE values ranged from 0.0267 to 0.0310. The results show that a highly accurate model can still be confidently wrong, and that calibration should be evaluated alongside accuracy before trusting a model's predictions.

## Keywords

calibration, model calibration, Expected Calibration Error, ECE, model trust, AI trust, AI security, Random Forest, Logistic Regression, SVM, Support Vector Machine, machine learning, probability calibration, confidence, accuracy, digits dataset, breast cancer dataset

## Contents

- `The_Confident_Wrong_Answer.ipynb` — companion notebook (also available in Colab, linked above)
- `Adjimon_Kouatonou_The_Confident_Wrong_Answer_Research_Paper_9.pdf` — Paper 9 (PDF)

## Citation

Kouatonou, Adjimon (2026). *The Confident Wrong Answer: Why Accuracy Alone Cannot Tell You Whether to Trust an AI Model*. Zenodo. DOI: 10.5281/zenodo.25096766

## Author

Adjimon Kouatonou — ORCID: https://orcid.org/0009-0005-5500-4919
