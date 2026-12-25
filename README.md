<p align="center"><img width="100%" src="assets/branding/banner.svg" alt="CodeGuard AI — Predict defects. Prioritize testing. Improve software quality."></p>

<p align="center"><strong>Which modules should your team review first?</strong><br>
CodeGuard AI uses 21 static software metrics to flag modules that may contain defects.<br>
Developers and QA teams can use those flags to plan reviews and tests.</p>

<p align="center">
<img width="279" src="assets/branding/category.svg" alt="Quality engineering and defect prediction">
<img width="163" src="assets/branding/runtime.svg" alt="Local scoring in Python">
<img width="129" src="assets/branding/stack.svg" alt="Scikit-learn">
<img width="136" src="assets/branding/charts.svg" alt="Streamlit and Plotly">
</p>

<p align="center"><a href="#overview">Overview</a> · <a href="#live-preview">Live preview</a> · <a href="#features">Features</a> · <a href="#architecture">Architecture</a> · <a href="#performance">Performance</a> · <a href="#editions">Editions</a> · <a href="#faq">FAQ</a> · <a href="#author">Author</a></p>
<p align="center"><strong>Coming Soon on Agensi.io</strong> · <a href="docs/EDITIONS.md">Choose an edition</a></p>

## Overview

### The problem

A release may touch more modules than a team can review in depth. Large files and complex branches deserve attention, but size alone tells a reviewer little about where defects might appear. Which change gets the next hour of testing?

### The solution

Supply measurements from your existing metrics tool. CodeGuard AI checks the inputs, processes them locally and returns a review flag and a signed score. Use the flag alongside change history, coverage gaps and the consequences of a failure. A reviewer still needs to inspect the code.

## Live preview

<p align="center"><a href="assets/demo/demo.mp4"><img src="assets/demo/demo.gif" width="94%" alt="Dashboard walkthrough from module measurements to a two-row batch and model evaluation"></a><br>
<a href="assets/demo/demo.mp4"><strong>Watch the full HD recording (MP4)</strong></a> · <a href="https://raw.githubusercontent.com/MoSayed335/CodeGuard-AI-Showcase/main/assets/demo/demo.mp4">Direct download</a></p>

The recording shows the full project dashboard with historical KC1 charts and two illustrative inputs. Pro has a focused review dashboard. Basic runs from the command line. [Compare the screens and exports](docs/EDITIONS.md).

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

## Editions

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

[Compare file limits and workflows](docs/EDITIONS.md)

## Product availability

<p align="center"><strong>Coming Soon on Agensi.io</strong><br>Basic and Pro listing links will appear here once verified.</p>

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

**What is CodeGuard AI?** A tool that uses software measurements to flag modules for review.

**Who is it for?** Developers, testers and researchers who already have consistent module-level metrics.

**Which formats can I use?** Both editions accept one JSON object. Pro also accepts batches in CSV. Each module needs 21 measurements.

**Can I paste raw source code?** No. Measure the module first with a compatible metrics tool.

**Does it run locally?** Yes. A local Python process scores the inputs. Pro can also open a dashboard in your browser.

**Do I need internet access?** Basic scoring runs offline with Python installed. Pro dashboard setup needs dependencies from a package index or a local cache. Scoring itself needs no hosted inference service. An external agent may have its own network requirements.

**How do Basic and Pro differ?** Both use the same classifier. Choose Pro for batch work, visual analysis and benchmark exports.

**Does a negative result guarantee bug-free code?** No. The benchmark includes missed defects. Keep normal reviews and tests in place.

**Is the source public?** This showcase contains no implementation. The commercial edition packages are distributed separately.

**Where can I get it?** Agensi.io is the planned marketplace. No verified purchase links are available yet.

[More questions about scoring and .NET](docs/FAQ.md)

## Commercial notice

This public showcase contains documentation and media. The commercial implementation, trained models and distribution packages are maintained separately. [Rights and third-party notices](NOTICE.md)

## Author

<p align="center"><strong>Mohamed Sayed Abdelkader</strong><br>Backend .NET Developer<br>Software Engineering | QA | Application Security</p>
<p align="center">
<a href="https://github.com/MoSayed335"><img src="assets/branding/github.svg" alt="GitHub"></a>
<a href="https://www.linkedin.com/in/mo7amed-abdelkader/"><img src="assets/branding/linkedin.svg" alt="LinkedIn"></a>
<a href="https://mosayed335.github.io/MYPortfolio/"><img src="assets/branding/portfolio.svg" alt="Portfolio"></a>
</p>

---

<p align="center"><img src="assets/branding/logo.svg" width="44" alt="CodeGuard AI"><br><strong>CodeGuard AI</strong> · Software quality engineering</p>
