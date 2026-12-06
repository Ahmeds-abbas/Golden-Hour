# Golden Hour

Financial crime detection and intervention optimisation | IBM Z Datathon 2026 | Team Byte Club

## The idea

Detecting money laundering is only part of the problem. By the time a suspicious account is flagged, the money may have already moved through several other accounts.

We wanted to explore what happens after detection. Given a network of suspicious transactions, which accounts should a bank prioritise for intervention, and how can it disrupt the flow of illicit funds without unnecessarily restricting other accounts?

Golden Hour combines machine learning, transaction network analysis and intervention optimisation to address that question.

## How it works

The project is split into three main stages:

1. **Detection:** XGBoost scores accounts based on their risk of involvement in suspicious activity.
2. **Optimisation:** Guardian V2 uses the transaction network and account risk scores to recommend targeted account holds, aiming to minimise unnecessary interventions.
3. **Explanation:** IBM Granite generates explanations for the recommendations to support human review.

The integrated dashboard brings these stages together, displaying the transaction network across three banks alongside Guardian's recommendations and the corresponding explanations.

## Results

We ran the pipeline sequentially on IBM LinuxONE, starting from the cleaned transaction dataset.

| Metric | Result |
| --- | ---: |
| Accounts scored | 101,134 |
| Guardian V2 recommendations | 10 |
| IBM Granite explanations generated and reviewed | 10 |

Account IDs and risk scores were checked for consistency across the pipeline. During the explanation review, we corrected one factual error and three wording issues.

[End-to-end verification and evidence](docs/e2e_evidence/README.md)

## Demo

[Open the Guardian V2 dashboard](demo/golden_hour_final_v2.html)

Download the HTML file and open it locally in a browser. GitHub's file preview does not execute the dashboard.

## Limitations

The evaluation uses synthetic transaction data and is retrospective rather than live. The verified run starts from the cleaned dataset, not raw-data preparation. The detection evaluation also has known sampling and temporal limitations.

No real accounts were frozen and no actual funds were recovered. The recommendations are intended to support human decision-making, not to automatically restrict accounts.

## What we took away

A high risk score does not necessarily tell a bank where to intervene. The interesting part of this project was connecting detection to a practical intervention decision while keeping that decision explainable and subject to review.
