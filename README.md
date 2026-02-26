CausalLift
A Doubly Robust Uplift Modeling Engine for Cost-Aware Policy Optimization
Overview

CausalLift is an end-to-end causal machine learning pipeline designed to estimate heterogeneous treatment effects (uplift) and optimize intervention strategies under budget constraints.

Unlike standard response prediction models, this project focuses on incremental causal impact estimation and converts model outputs into decision-ready targeting policies.

Problem Statement

In observational marketing data, treatment assignment is non-random and heavily imbalanced (85% treated). The objective is to:

Estimate Conditional Average Treatment Effect (CATE)

Rank customers by incremental impact

Evaluate policies using doubly robust estimators

Optimize targeting under budget constraints

Dataset

Criteo Uplift Modeling Dataset

1.4M observations

12 numerical features

Treatment indicator

Binary conversion outcome

Strong treatment imbalance (85% treated)

Methodology
1. T-Learner (Logistic Regression)

Separate outcome models for treated and control

Individual uplift = μ₁(x) − μ₀(x)

Incremental gain evaluation

2. X-Learner

Pseudo-outcome construction

Propensity-weighted combination

Better handling of imbalance

3. Gradient Boosting (LightGBM)

Rare-event handling via scale_pos_weight

Regularization and subsampling

Probability clipping for stability

4. Policy Evaluation

Inverse Propensity Scoring (IPS)

Doubly Robust (AIPW) Estimation

Cross-fitting

Bootstrap confidence intervals

5. Budget-Constrained Optimization

Policy value evaluated across targeting fractions

Optimal targeting rate identified via DR estimation

Key Results

Logistic T-Learner produced stable uplift ranking

Model significantly outperformed random targeting

Doubly robust policy value positive but modest

Optimal targeting fraction ≈ 50%

Treatment broadly beneficial with mild heterogeneity

Why This Matters

Most marketing models optimize response probability.
CausalLift optimizes incremental impact.

This prevents:

Wasted budget on sure responders

Misleading high-AUC but low-uplift models

Incorrect decision policies

Technical Highlights

1.4M-row scalable pipeline

Rare-event stabilization

Orthogonalized policy evaluation

Bootstrap uncertainty quantification

Decision-level optimization layer

Limitations

Observational data (unobserved confounding possible)

Strong treatment imbalance

Mild heterogeneity in dataset

Future Work

Multi-fold cross-fitting

Sensitivity analysis to hidden confounding

Uplift calibration techniques

Dynamic treatment effect modeling

Author

Niraj Karande
Data Analyst | Causal ML | Decision Intelligence
