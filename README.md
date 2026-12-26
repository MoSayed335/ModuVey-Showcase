<p align="center"><img width="100%" src="assets/branding/banner.svg" alt="ModuVey — Predict defects. Prioritize testing. Improve software quality."></p>

<p align="center"><strong>Which modules should your team review first?</strong><br>
Give your AI agent 21 static metrics per module. ModuVey flags candidates for closer review.<br>Check a single JSON record with Basic or plan a batch of tests with Pro.</p>

<p align="center">
<img width="279" src="assets/branding/category.svg" alt="Quality engineering and defect prediction">
<img width="163" src="assets/branding/runtime.svg" alt="Local scoring in Python">
<img width="129" src="assets/branding/stack.svg" alt="Scikit-learn">
<img width="136" src="assets/branding/charts.svg" alt="Streamlit and Plotly">
</p>

<p align="center"><a href="#moduvey-basic">Basic demo</a> · <a href="#moduvey-pro">Pro demo</a> · <a href="#live-preview">General demo</a> · <a href="#features">Features</a> · <a href="#architecture">Architecture</a> · <a href="#performance">Performance</a> · <a href="#editions">Compare</a> · <a href="#faq">FAQ</a> · <a href="#author">Author</a></p>
<p align="center"><a href="https://www.agensi.io/skills/moduvey-basic-ai-software-defect-risk-predictor"><img src="assets/branding/agensi-basic.svg" alt="Basic on Agensi"></a> &nbsp; <a href="https://www.agensi.io/skills/moduvey-pro-ai-defect-prediction-software-quality-analyt"><img src="assets/branding/agensi-pro.svg" alt="Pro on Agensi"></a><br><a href="https://www.agensi.io/creators/mohamed-sayed-1">Mohamed Sayed Abdelkader on Agensi</a></p>

## Editions

**Choose Basic** for one review decision at a time. **Choose Pro** if you need a CSV review queue, charts or reports to share with a team. Both skills use the same classifier and give the same label and score for identical measurements.

| Capability | Basic | Pro |
|:--|:--|:--|
| Single module · JSON input and output | Yes | Yes |
| Local CLI and agent skill | Yes | Yes |
| CSV batch validation and scoring | — | Up to 10,000 rows and 10 MB |
| Interactive dashboard | — | Five local dashboard pages |
| Analytics | Signed score and metric summary | Also score distributions and PCA plots |
| Feature importance and classifier comparison | — | Validation and benchmark views |
| Clustering | — | Group assignment and profiles |
| Exports | Single result JSON | Also batch CSV or JSON and benchmark JSON |
| Setup | Python 3.13 standard library | Python 3.13 plus Streamlit, pandas and Plotly for the dashboard |
| Marketplace | [Basic on Agensi](https://www.agensi.io/skills/moduvey-basic-ai-software-defect-risk-predictor) | [Pro on Agensi](https://www.agensi.io/skills/moduvey-pro-ai-defect-prediction-software-quality-analyt) |

[Compare file limits and workflows](docs/EDITIONS.md)

### ModuVey Basic

**Check one module before code review.** Give your agent a JSON record from a metrics tool. Basic checks the 21 fields for missing values, invalid counts and inconsistent totals. It returns a predicted label, a signed score and key measurements in JSON. Scoring runs offline with Python alone.

> **Try asking your agent**
>
> Check this module’s metrics. If the counts disagree, tell me what to fix. Otherwise, report the review flag and signed score.

In this CLI walkthrough, the first module scores **−0.89938**. For the next module, 100 operators and 80 operands require 180 tokens. Basic rejects 179. After correction, the score is **+1.03085**, so the second module goes to review.

<p align="center">
<a href="assets/demo/ModuVey-Basic-Demo.mp4"><img src="assets/demo/ModuVey-Basic-Demo.gif" width="96%" alt="Basic CLI walkthrough showing a JSON check, a rejected token count and a corrected prediction"></a><br>
<a href="assets/demo/ModuVey-Basic-Demo.mp4"><strong>Watch Basic in HD · 0:30</strong></a> &nbsp; · &nbsp; <a href="https://raw.githubusercontent.com/MoSayed335/ModuVey-Showcase/main/assets/demo/ModuVey-Basic-Demo.mp4">Download MP4</a>
</p>
<p align="center"><a href="https://www.agensi.io/skills/moduvey-basic-ai-software-defect-risk-predictor"><img src="assets/branding/agensi-basic.svg" alt="Basic on Agensi"></a></p>

### ModuVey Pro

**Build a review queue for a release.** Pro includes the single-module workflow and accepts CSV batches. It checks the whole file before scoring and keeps results in input order so you can match each flag to its original row.

> **Try asking your agent**
>
> Review my metrics CSV. List the flagged row numbers, summarize the workload and save the results as CSV and JSON.

The demo uses two illustrative records. **One of two rows is flagged.** The dashboard lets you explore the scores and export the results. Its separate KC1 benchmark shows how the model performed on historical data.

| Dashboard page | What you can check |
|:--|:--|
| Single module | Enter measurements and inspect the label and score. |
| Batch review | Upload a CSV, see the flag count and compare module profiles. |
| Model performance | Compare validation results and inspect errors on held-out KC1 modules. |
| Feature importance | See how shuffling each metric affected validation F1. |
| Clustering | Explore groups of similar modules without treating groups as defect labels. |

<p align="center">
<a href="assets/demo/ModuVey-Pro-Demo.mp4"><img src="assets/demo/ModuVey-Pro-Demo.gif" width="96%" alt="Pro dashboard walkthrough from single prediction to CSV review, benchmark analysis and exports"></a><br>
<a href="assets/demo/ModuVey-Pro-Demo.mp4"><strong>Watch Pro in HD · 0:52</strong></a> &nbsp; · &nbsp; <a href="https://raw.githubusercontent.com/MoSayed335/ModuVey-Showcase/main/assets/demo/ModuVey-Pro-Demo.mp4">Download MP4</a>
</p>
<p align="center"><a href="https://www.agensi.io/skills/moduvey-pro-ai-defect-prediction-software-quality-analyt"><img src="assets/branding/agensi-pro.svg" alt="Pro on Agensi"></a></p>

**Before you start** · Both skills need precomputed measurements. They cannot read raw source code. A positive score flags a module for review. The score is not a probability. [See all skills by Mohamed on Agensi](https://www.agensi.io/creators/mohamed-sayed-1).

## Overview

### The problem

A release may touch more modules than a team can review in depth. Large files and complex branches deserve attention, but size alone tells a reviewer little about where defects might appear. Which change gets the next hour of testing?

### The solution

Supply measurements from your existing metrics tool. ModuVey checks the inputs, processes them locally and returns a review flag and a signed score. Use the flag alongside change history, coverage gaps and the consequences of a failure. A reviewer still needs to inspect the code.

## Live preview

**General project demo** · This walkthrough includes the research dashboard. For the exact experience in each skill, see [Basic](#moduvey-basic) or [Pro](#moduvey-pro).

<p align="center"><a href="assets/demo/demo.mp4"><img src="assets/demo/demo.gif" width="94%" alt="Dashboard walkthrough from module measurements to a two-row batch and model evaluation"></a><br>
<a href="assets/demo/demo.mp4"><strong>Watch the full HD recording (MP4)</strong></a> · <a href="https://raw.githubusercontent.com/MoSayed335/ModuVey-Showcase/main/assets/demo/demo.mp4">Direct download</a></p>

## Features

| Task | What you can do |
|:--|:--|
| Check one module | Submit a JSON record and read the predicted label, score and key measurements. |
| Connect an agent | Pass measurements to the local CLI and return structured JSON to an agent workflow. |
| Plan a batch review | Validate a CSV, inspect flags and export results in input order with Pro. |
| Understand a result | Explore score distributions and see which metrics matter most across validation folds. |
| Compare classifiers | Examine validation results separately from the selected model’s final test. |
| Explore module structure | Compare groups of similar modules using clustering and a two-dimensional view. |

[Read the feature guide](docs/FEATURES.md)

## Screenshot gallery

These screens show the full research project. The [Pro walkthrough](#moduvey-pro) shows the five pages included with the skill.

![Overview with class distribution and performance on held-out modules](assets/screenshots/overview.png)

| Software metrics and defect labels | Single module and signed score |
|:--|:--|
| ![Size and complexity](assets/screenshots/analytics.png) | ![Single prediction](assets/screenshots/prediction.png) |
| **Batch review and export** | **Test errors and trade-offs** |
| ![One flag across two illustrative inputs](assets/screenshots/batch-prediction.png) | ![Confusion matrix and curves](assets/screenshots/model-performance.png) |
| **Feature importance across folds** | **Clusters of similar modules** |
| ![Mean drop in F1](assets/screenshots/feature-importance.png) | ![PCA and cluster profiles](assets/screenshots/clustering.png) |

## Architecture

![Path from submitted metrics through validation and scoring to dashboard review and export](assets/diagrams/architecture.svg)

<details>
<summary>See the input and output paths by edition</summary>

```mermaid
flowchart TD
    A[User or AI agent] --> B[Single JSON record]
    A --> C[Pro CSV batch]
    B --> D[Validate measurements]
    C --> D
    D -->|Invalid| E[Correct input]
    D -->|Valid| F[Process metrics]
    F --> G[Machine learning engine]
    G --> H[Prediction results]
    H --> I[Local JSON]
    H --> J[Pro analytics dashboard]
    J --> K[Exported reports]
```

</details>

## How it works

![Six steps from input to testing and export](assets/diagrams/workflow.svg)

In the demo, the 12-line module returns a score of **−0.8994**. The second module gets a positive score, so the reviewer looks at it first. The score is uncalibrated. It cannot tell you the percentage chance of finding a bug.

## Technology stack

| Area | Technology and purpose |
|:--|:--|
| Local prediction | Python for input checks and offline scoring |
| Machine learning | Scikit-learn for training and evaluation |
| Data analytics | Pandas and NumPy for tabular and numerical analysis |
| Interactive review | Streamlit and Plotly for charts and dashboard controls |

## Performance

**NASA KC1 · [OpenML 1067, version 1](https://www.openml.org/d/1067)**

The study reserved 422 of 2,109 modules for testing. Identical feature vectors stayed together. Five-fold grouped validation on the other 1,687 modules compared logistic regression, K-nearest neighbors, a support vector machine and a decision tree against a baseline. Tuned logistic regression achieved a mean validation F1 of **0.4844** and was selected before final testing.

| Held-out accuracy | Precision | Recall | F1 | ROC-AUC |
|---:|---:|---:|---:|---:|
| 80.33% | 39.77% | 53.85% | 0.4575 | 0.8008 |

**What the review queue contained** · Of 88 flags, 35 matched reported defects and 53 were false alarms. The classifier missed 30 of the 65 modules with reported defects. Simply marking every module negative would score higher on accuracy while catching none. Keep testing unflagged modules.

KC1 is a historical benchmark. Results on a modern codebase depend on its measurement conventions, language and defect reporting practices. Validate locally before using the scores to allocate testing time.

## Use cases

| Audience | Example decision |
|:--|:--|
| Developers | Which changed module deserves a second reviewer? |
| QA engineers | Where would additional edge-case tests help? |
| Testing teams | Which modules should enter the next exploratory testing session? |
| Engineering students | Why does a classifier with good accuracy still miss defects? |
| Quality researchers | How do size and complexity vary across module groups? |
| AI agent workflows | Which validated records should be surfaced for human review? |

## Future roadmap

These are possible extensions. Neither edition currently includes them.

- [ ] C# source code metrics extraction
- [ ] Roslyn integration
- [ ] GitHub Actions integration
- [ ] Pull request risk assessment
- [ ] ASP.NET Core API integration
- [ ] CI/CD integration
- [ ] Additional language support
- [ ] Cross-project defect prediction

## FAQ

**What is ModuVey?** A tool that uses software measurements to flag modules for review.

**Who is it for?** Developers, testers and researchers who already have consistent module-level metrics.

**Which formats can I use?** Both editions accept one JSON object. Pro also accepts batches in CSV. Each module needs 21 measurements.

**Can I paste raw source code?** No. Measure the module first with a compatible metrics tool.

**Does it run locally?** Yes. A local Python process scores the inputs. Pro can also open a dashboard in your browser.

**Do I need internet access?** Basic scoring runs offline with Python installed. Pro dashboard setup needs dependencies from a package index or a local cache. Scoring itself needs no hosted inference service. An external agent may have its own network requirements.

**How do Basic and Pro differ?** Both use the same classifier. Choose Pro for batch work, visual analysis and benchmark exports.

**Does a negative result guarantee bug-free code?** No. The benchmark includes missed defects. Keep normal reviews and tests in place.

**Is the source public?** This showcase contains no implementation. The commercial edition packages are distributed separately.

**Where can I get it?** Visit [ModuVey Basic](https://www.agensi.io/skills/moduvey-basic-ai-software-defect-risk-predictor) or [ModuVey Pro](https://www.agensi.io/skills/moduvey-pro-ai-defect-prediction-software-quality-analyt) on Agensi. You can also [browse the creator profile](https://www.agensi.io/creators/mohamed-sayed-1).

[More questions about scoring and .NET](docs/FAQ.md)

## Commercial notice

This public showcase contains documentation and media. The commercial implementation, trained models and distribution packages are maintained separately. [Rights and third-party notices](NOTICE.md)

## Author

<p align="center"><strong>Mohamed Sayed Abdelkader</strong><br>Backend .NET Developer<br>Software Engineering | QA | Application Security</p>
<p align="center">
<a href="https://www.agensi.io/creators/mohamed-sayed-1"><img src="assets/branding/agensi-creator.svg" alt="Creator on Agensi"></a>
<a href="https://github.com/MoSayed335"><img src="assets/branding/github.svg" alt="GitHub"></a>
<a href="https://www.linkedin.com/in/mo7amed-abdelkader/"><img src="assets/branding/linkedin.svg" alt="LinkedIn"></a>
<a href="https://mosayed335.github.io/MYPortfolio/"><img src="assets/branding/portfolio.svg" alt="Portfolio"></a>
</p>

---

<p align="center"><img src="assets/branding/logo.png" width="72" alt="ModuVey"><br><strong>ModuVey</strong> · Software quality engineering</p>
