# Frequently asked questions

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

**Can I apply this to a modern .NET service?** Only as an experiment with compatible metrics. Evaluate on your own labeled modules before relying on the ranking. The KC1 study cannot measure accuracy on a new codebase.

**Is a score of 0.8 an 80% chance of a defect?** No. The signed score describes the side of the decision boundary and relative position. There is no calibrated probability.

[Compare editions](EDITIONS.md) · [Return to showcase](../README.md)
