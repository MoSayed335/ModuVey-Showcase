# From measurements to a review queue

## Prepare the measurements

Use the same module boundaries and metric definitions across your project. Provide size and line counts, complexity, branches, operator and operand counts, and Halstead measures. Exclude names, labels and source text. The validator checks required fields, finite nonnegative values, whole counts and consistent token totals.

## Review one module

In the recorded example a 12-line module with cyclomatic complexity 2 returns **Non-Defective** with a score of **−0.8994**. A positive score flags a module for review. A flag does not locate a faulty line or establish a root cause.

## Work through a batch

The two illustrative modules in the recording yield one flag. Review that module alongside change history, test coverage and business impact. The second module still needs its normal tests. Pro preserves row order for matching results back to your own records.

## Read the evidence

- **Model comparison** shows how different classifiers handled the same validation folds. The held-out test describes the selected model only.
- **Feature importance** shows how much validation F1 changed after one metric was shuffled. Halstead difficulty had the largest average drop. Correlated metrics can share information.
- **Clustering** groups modules by similar measurements. The two KC1 groups describe structure. Neither group is a defect label.

[Watch the demo](../assets/demo/demo.mp4) · [Compare editions](EDITIONS.md) · [Return to showcase](../README.md)
