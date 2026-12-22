# The Confident Wrong Answer: Why Accuracy Alone Cannot Tell You Whether to Trust an AI Model

**Model calibration | Expected Calibration Error (ECE) | AI trust | AI security | Random Forest | Logistic Regression | Support Vector Machine (SVM) | machine learning | probability calibration | confidently wrong**

**DOI:** [10.5281/zenodo.25427977](https://doi.org/10.5281/zenodo.25427977)

**Zenodo record:** https://zenodo.org/records/25427977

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

Kouatonou, Adjimon (2026). *The Confident Wrong Answer: Why Accuracy Alone Cannot Tell You Whether to Trust an AI Model*. Zenodo. DOI: 10.5281/zenodo.25427977

## Author

Adjimon Kouatonou — ORCID: https://orcid.org/0009-0005-5500-4919

Research Paper No. 9. Adjimon Kouatonou, MBA, Mercy University. ORCID 0009-0005-5500-4919.

## Full results (seed 42)

| Dataset (test n) | Model | Accuracy | Mean confidence | ECE | Log loss | High-confidence errors |
|---|---|---:|---:|---:|---:|---:|
| Digits (450) | Logistic Regression | 97.78% | 94.98% | 0.0280 | 0.1035 | 2 |
| Digits (450) | Random Forest | 96.89% | 76.21% | 0.2107 | 0.3285 | 0 |
| Digits (450) | SVM | 98.00% | 92.81% | 0.0545 | 0.1253 | 1 |
| Wine (45) | Logistic Regression | 100.00% | 94.33% | 0.0567 |  |  |
| Wine (45) | Random Forest | 100.00% | 88.95% | 0.1105 |  |  |
| Wine (45) | SVM | 97.78% | 94.13% | 0.0501 |  |  |
| Breast cancer (143) | Logistic Regression | 98.60% | 95.75% | 0.0285 |  |  |
| Breast cancer (143) | Random Forest | 95.80% | 93.58% | 0.0310 |  |  |
| Breast cancer (143) | SVM | 97.90% | 95.23% | 0.0267 |  |  |

High-confidence errors are errors at 90% confidence or higher on digits.

## Links

- DOI: https://doi.org/10.5281/zenodo.25427977
- Zenodo: https://zenodo.org/records/25427977
- Colab: https://colab.research.google.com/drive/1566HcAugFq8qHYnrJ3FdBVFM5TCIp7jZ?usp=sharing
- ResearchGate: https://www.researchgate.net/publication/419223754
- LinkedIn Article: https://www.linkedin.com/pulse/your-ai-says-95-confident-should-you-believe-adjimon-kouatonou--ut0lc/
- LinkedIn newsletter: https://www.linkedin.com/pulse/confident-wrong-answer-adjimon-kouatonou--ds72c/
- Medium: https://medium.com/@adjimonkouatonou/your-ai-says-95-confident-should-you-believe-it-f8f28c8898a5
- ORCID: https://orcid.org/0009-0005-5500-4919
- Research hub: https://kadjimonn-cell.github.io/

- Academia.edu: https://www.academia.edu/183970526/The_Confident_Wrong_Answer_Why_Accuracy_Alone_Cannot_Tell_You_Whether_to_Trust_an_AI_Model
- Google Scholar: https://scholar.google.com/citations?user=yf0qPNsAAAAJ&hl=en
- LinkedIn announcement: https://www.linkedin.com/posts/adjimonkouatonou_ai-model-calibration-ugcPost-7537270557936046080-fqIS/
- LinkedIn carousel: https://www.linkedin.com/feed/update/urn:li:activity:7537191861166288899/

## License

Creative Commons Attribution 4.0 International (CC BY 4.0). See `LICENSE`.
