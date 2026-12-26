# Choosing an edition

Choose **Basic** when a person or agent checks one module at a time. Choose **Pro** when you need to compare a queue of modules or explain a decision to a team. Upgrading changes the workflow. Both editions give the same prediction for the same valid module.

| Capability | Basic | Pro |
|:--|:--|:--|
| Single module · JSON input and output | Yes | Yes |
| Local CLI and agent skill | Yes | Yes |
| CSV batch validation and scoring | — | Up to 10,000 rows |
| Interactive dashboard | — | Single and batch review |
| Analytics | Signed score and metric summary | Also score distributions and PCA plots |
| Feature importance and classifier comparison | — | Validation and benchmark views |
| Clustering | — | Group assignment and profiles |
| Exports | Single result JSON | Also batch CSV or JSON and benchmark JSON |

## Watch the skills in use

| Edition | Walkthrough | Agensi |
|:--|:--|:--|
| Basic | [One JSON record and input correction](../assets/demo/ModuVey-Basic-Demo.mp4) | [View Basic](https://www.agensi.io/skills/moduvey-basic-ai-software-defect-risk-predictor) |
| Pro | [Five dashboard pages and CSV review](../assets/demo/ModuVey-Pro-Demo.mp4) | [View Pro](https://www.agensi.io/skills/moduvey-pro-ai-defect-prediction-software-quality-analyt) |

The examples use illustrative measurements. The same 60-line module is flagged in both workflows. Pro adds tools for comparing multiple records and sharing results.

[Browse Mohamed’s Agensi profile](https://www.agensi.io/creators/mohamed-sayed-1)

## Before you choose

- Basic expects one JSON object up to 65,536 bytes. Its command line can read a file or standard input.
- Pro accepts CSV files up to 10,000,000 bytes and 10,000 data rows. Fix any invalid row before scoring the batch. Match results to inputs by row order.
- The recorded project dashboard includes dataset exploration for the KC1 study. Pro has its own focused interface. The research explorer and its dataset are outside the edition comparison.

[View capabilities](FEATURES.md) · [Return to showcase](../README.md)
