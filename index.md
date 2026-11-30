---
layout: default
title: AI Tools Battle
---
<div style="display: flex; align-items: center; gap: 20px;">
  <img src="mlw.png"
       alt="AI Tools Battle Logo"
       width="90"
       style="height: auto;">

  <h1 style="margin: 0;">
    Machine Learning Week Europe 2026
  </h1>
</div>

## Tool Battle: Classical ML vs. Transformers vs. LLM Agents - Which approach detects fake news best in 60 minutes?

## Competition Overview

Tool Battle is a 60-minute, hands-on competition that compares classical machine learning, transformer models and LLM-based agents on a single task: fake news detection. All participants work with the same dataset and the same time limit, and they are free to choose their own methods and tools.

Can a carefully engineered TF-IDF model still outperform a transformer? Can an LLM agent outperform both? Participants may follow any of these approaches:

- **Classical machine learning.** TF-IDF, SVD, logistic regression, LightGBM and related methods: fast, lightweight and well established, with an emphasis on sound feature engineering.
- **Transformers.** DistilBERT, RoBERTa and similar models, used as embedding extractors or fine-tuned on a free Colab GPU.
- **LLM agents and APIs.** Zero-shot and few-shot prompting, agentic pipelines, and models such as GPT, Claude or Gemini used directly as classifiers, with no training loop required.
- **Hybrid solutions.** Any combination of the approaches above.

Participants may write all of their code themselves or use AI coding assistants such as ChatGPT, Claude Code, Cursor or Codex. AI-assisted development, including vibe coding, is explicitly permitted.

Solutions are ranked on two leaderboards, one for predictive performance and one for analytical quality, so the highest score is not the only route to the top: a clean, well-justified simple model can rank above a more elaborate one.

**Prerequisites:** a laptop, basic Python programming skills, access to Google Colab or an alternative environment for text analytics, such as an LLM API.

## Competition Objective

The primary objective of Tool Battle is to explore how different AI tools, machine learning techniques and analytical approaches can be applied to fake news detection within a limited time.

Participants aim to build an effective fake news detector and to achieve the highest possible **ROC-AUC score**. They may use **any tools, methods or technologies**, including traditional machine learning algorithms, large language models (LLMs), AI coding assistants and other AI-based approaches.

**The competition is not only about achieving the highest ROC-AUC score. It is equally about demonstrating how effectively participants can use modern AI tools to develop, evaluate and explain their solutions.**

## Evaluation Criteria

Submissions are evaluated using **two complementary approaches**, each with its own leaderboard.

### 1. Quantitative Evaluation: ROC-AUC Score

The first evaluation is based on the **ROC-AUC score** calculated from the submitted predictions on the hidden labels of the test dataset. This metric measures how effectively a model distinguishes between fake and non-fake statements. Higher scores indicate better classification performance.

### 2. Qualitative Evaluation: Analysis of Approaches

The second evaluation is based on the submitted `report.txt` files, which are reviewed by an LLM agent under expert supervision. The review assesses:

- The methods, models and tools selected.
- The quality and depth of the fake news detection analysis.
- The correctness of the approach, including the absence of data leakage.
- The validity and interpretation of the reported validation ROC-AUC scores.
- The creativity and effectiveness of the proposed approach.
- The clarity of the explanations and conclusions.

This evaluation recognises not only strong predictive performance but also **innovative, well-reasoned and analytically sound solutions**.

## Data

The competition dataset consists of fake and non-fake statements derived from the well-known [LIAR2 dataset](https://huggingface.co/datasets/chengxuphd/liar2). The original dataset has been simplified into a **binary classification task**, where the target variable `label` indicates whether a statement is fake:

- **1**: fake news
- **0**: not fake news

The data is available at [https://github.com/mlweu2026-tool-battle/data](https://github.com/mlweu2026-tool-battle/data).

## Result Submission

Each participant must submit two files: `submission.csv` and `report.txt`.

#### 1. `submission.csv`: Prediction Results

This file must contain the predicted probability that each statement in the test dataset is fake news.

- The file must have the header `id,prediction`.
- Each prediction must be a probability between **0 and 1**.
- Higher values indicate a greater predicted probability that the statement is fake.
- Predictions must follow the same order as the entries in the test dataset.

```csv
id,prediction
0,0.92
1,0.15
```

#### 2. `report.txt`: Methods and Results

This plain-text file, **no larger than 10 KB**, must briefly describe the participant's approach, including:

- The tools, algorithms and models used for fake news detection.
- The main preprocessing, feature engineering and modelling steps.
- The ROC-AUC scores obtained on the validation dataset.
- Any additional analysis, experiments or improvements performed.
- A brief explanation of the final approach and its results.

Participants are encouraged to describe not only their final solution but also the reasoning behind their methodological choices.

**[Submit your results](https://script.google.com/macros/s/AKfycbxLhtN40Ir_Y1dcfAzv31loGUyacIxop9kv1CvxGqRtSYu2_ZB86EtnYMH6ujv98YTGXw/exec)**

## Leaderboards

### Leaderboard 1: Predictive Performance (ROC-AUC)

| AUC Rank | User | AUC |
|:--:|:--|--:|
| 1 | Martin Szugat Submission #2 | 0.96649 |
| 2 | Timotej Giacomelli | 0.95547 |
| 3 | Matthias Göbel | 0.89830 |
| 4 | Dean Abbott | 0.89555 |
| 5 | whistleblower | 0.89388 |
| 6 | Nina 2 | 0.89024 |
| 7 | Sü Suri | 0.88153 |
| 8 | Nina | 0.88019 |
| 9 | Romina Mirshekar | 0.87862 |
| 10 | Martin Szugat Submission #1 | 0.87081 |
| 11 | Simcha | 0.86346 |

### Leaderboard 2: Analytical Quality (Report Review)

| Report Rank | User | AUC Rank | Comments |
|:--:|:--|:--:|:--|
| 1 | Matthias Göbel | 3 | **Approach:** Hybrid sparse features and frozen transformer embeddings<br>**Methods:** Joint logistic regression over word/character TF-IDF, encoded metadata, and weighted e5-small-v2 embeddings.<br>**Validation:** Five-fold OOF AUC 0.8731; temporal 0.8915; speaker-grouped 0.8584; baseline OOF 0.8663.<br>**Test AUC:** Test 0.89830 exceeds OOF 0.8731 and approaches temporal 0.8915; strong performance without an obvious leakage-driven discrepancy.<br>**+** Exceptional ablations, harder validation splits, uncertainty analysis, and explicit correction of earlier results.<br>**+** Careful cross-fitting controls and unusually candid discussion of source priors, memorisation, and selection bias.<br>**−** Extensive configuration searches reuse the same folds; no untouched estimate.<br>**−** Next-steps section inconsistently lists larger encoders and boosting already reported as tried. |
| 2 | Timotej Giacomelli | 2 | **Approach:** LLM-led hybrid rank ensemble<br>**Methods:** Claude Opus few-shot scoring blended with Sonnet, fine-tuned RoBERTa, frozen MPNet, and classical text/metadata models.<br>**Validation:** Holdout AUC: Opus 0.9501; RoBERTa 0.8783; classical/transformers 0.8837; final 0.9557.<br>**Test AUC:** Test 0.95547 almost exactly matches validation 0.9557; supports consistency, but cannot exclude public-data memorisation.<br>**+** Extensive component comparisons, complementarity analysis, and blend-weight sensitivity checks.<br>**+** Transparent disclosure of possible pretrained contamination and differing final training procedures.<br>**−** Public PolitiFact exposure could explain substantial LLM gains; no contamination-controlled evaluation.<br>**−** Many models and blend choices share one holdout; exact prompts and model versions are absent. |
| 3 | Dean Abbott | 4 | **Approach:** Classical machine-learning ensemble with bootstrap bagging<br>**Methods:** Bagged TF-IDF logistic regression and LightGBM using SVD/NMF topics, cross-fitted target rates, nearest-neighbor rates, and metadata.<br>**Validation:** OOB-average AUC: logistic 0.8667; LightGBM 0.8596; final blend 0.8699; text-only 0.8094.<br>**Test AUC:** Test 0.89555 exceeds OOB 0.8699; no observed generalization collapse, although transductive preprocessing weakens strict OOB independence.<br>**+** Outstanding ablations, paired comparisons, subgroup diagnostics, and source-shortcut interpretation.<br>**+** Transparent bootstrap weighting and safeguards against duplicate-row target leakage.<br>**−** TF-IDF and topic models include OOB and test text, introducing disclosed unsupervised transductive contamination.<br>**−** Repeated OOB-driven experimentation creates selection optimism; no untouched or source-disjoint evaluation. |
| 4 | whistleblower | 5 | **Approach:** Hybrid lexical and transformer-based ensemble<br>**Methods:** TF-IDF logistic regression blended with Random Forest using frozen-BERT neural-head scores, cross-fitted source rates, and style features.<br>**Validation:** Five-fold mean AUC: logistic 0.8594±0.0090; forest 0.8567±0.0082; blend 0.8656±0.0088.<br>**Test AUC:** Test 0.89388 exceeds validation 0.8656; strong result, with reported cross-fitting reducing obvious supervised leakage risks.<br>**+** Careful nested group cross-fitting protects stacked predictions and target-rate features.<br>**+** Reports fold variability and consistent blend improvements; removes exact train–test statement matches.<br>**−** Exploratory selection still reuses outer-fold results; no independent final assessment.<br>**−** No source-disjoint or temporal evaluation, and limited discussion of pretrained contamination. |
| 5 | Martin Szugat Submission #2 | 1 | **Approach:** Zero-shot LLM and classical machine-learning blend<br>**Methods:** Equal-weight probability blend of an unspecified gateway LLM and custom TF-IDF logistic regression with metadata.<br>**Validation:** Linear holdout 0.8798; 200-row subset: linear 0.8702, LLM 0.9739, blend 0.9726.<br>**Test AUC:** Best test AUC 0.96649 broadly matches subset blend 0.9726; small-sample uncertainty and pretrained memorisation remain unresolved.<br>**+** Strong hidden-test discrimination supports the hybrid's practical effectiveness.<br>**+** Same-row component comparison clearly identifies the source of the performance improvement.<br>**−** LLM identity, prompt, subset selection, and contamination checks are missing.<br>**−** Conclusion contradicts the submitted blend; claimed browser-only deterministic approach is outdated. |
| 6 | Nina 2 | 6 | **Approach:** Classical machine-learning ensemble<br>**Methods:** Equal-weight logistic-regression ensemble combining metadata-as-text TF-IDF and statement TF-IDF with categorical one-hot features.<br>**Validation:** Holdout AUC: text 0.81189; metadata models 0.85397–0.86177; ensemble 0.86462.<br>**Test AUC:** Test 0.89024 exceeds validation 0.86462 by 0.02562; not evidence of leakage alone, but unexplained by this report.<br>**+** Detailed, reproducible pipeline description with explicit training-fold preprocessing.<br>**+** Strong discussion of dataset shortcuts and the limits of random-split evaluation.<br>**−** Identical report to submission 1 does not explain the different submitted predictions.<br>**−** Single-holdout selection and no full-data refit limit methodological strength. |
| 7 | Nina | 8 | **Approach:** Classical machine-learning ensemble<br>**Methods:** Equal-weight logistic-regression ensemble combining metadata-as-text TF-IDF and statement TF-IDF with categorical one-hot features.<br>**Validation:** Holdout AUC: text 0.81189; metadata models 0.85397–0.86177; ensemble 0.86462.<br>**Test AUC:** Test 0.88019 exceeds validation 0.86462 modestly; no clear evidence of harmful overfitting or label leakage.<br>**+** Clear preprocessing isolation, model specifications, and comparative experiments.<br>**+** Thoughtful discussion of source shortcuts, correlated records, and selection optimism.<br>**−** All model comparisons use one random holdout; source-disjoint generalization remains untested.<br>**−** Final models retain only 8,000 training rows rather than refitting on all labels. |
| 8 | Romina Mirshekar | 9 | **Approach:** Classical machine learning<br>**Methods:** Logistic regression using word/character TF-IDF over statements and metadata; comparison against statement-only word features.<br>**Validation:** Grouped holdout AUC: statement-only 0.8216; word/character features plus metadata 0.8557.<br>**Test AUC:** Test 0.87862 exceeds grouped holdout 0.8557; no clear overfitting signal, though one split limits certainty.<br>**+** Duplicate-aware grouping and training-only vectorization provide sensible leakage safeguards.<br>**+** Clear runtime comparison and appropriate distinction between pattern recognition and factual verification.<br>**−** Only two configurations and one split; character-feature and metadata gains are not isolated.<br>**−** Missing regularization and vectorizer settings reduce reproducibility; unseen-source robustness remains untested. |
| 9 | Martin Szugat Submission #1 | 10 | **Approach:** Classical machine learning<br>**Methods:** Custom TypeScript logistic regression with word TF-IDF, metadata tokens, and simple statement signals.<br>**Validation:** Holdout AUC: unigrams 0.7764; bigrams 0.7867; metadata/final 0.8619.<br>**Test AUC:** Test 0.87081 slightly exceeds validation 0.8619; broadly consistent, without an obvious overfitting signal.<br>**+** Explicit fold-local preprocessing and reproducible implementation details.<br>**+** Useful ablations, coefficient interpretation, and recognition of speaker-dependent generalization.<br>**−** Configuration selection reuses one holdout; no grouped or temporal evaluation.<br>**−** Near-label metadata such as 'sd:fake' warrants closer provenance scrutiny. |
| 10 | Simcha | 11 | **Approach:** Hybrid lexical and transformer ensemble<br>**Methods:** Word/character TF-IDF and mean-pooled frozen DistilBERT embeddings, separate logistic regressions, validation-tuned weighted averaging.<br>**Validation:** TF-IDF 0.81379; embeddings 0.82128; weighted ensemble 0.83310.<br>**Test AUC:** Test 0.86346 exceeds validation 0.83310; plausible split variation, but missing validation details prevent firm leakage conclusions.<br>**+** Component comparisons demonstrate complementary lexical and semantic signals.<br>**+** Reports the selected ensemble weights explicitly.<br>**−** Split construction, fold-local vectorization, and final refitting are unspecified.<br>**−** No uncertainty, contamination discussion, or analysis of generalization limitations. |
| 11 | Sü Suri | 7 | **Approach:** Classical machine learning<br>**Methods:** Metadata-enhanced logistic regression with regularization parameter search; feature engineering otherwise unspecified.<br>**Validation:** Stratified holdout AUC: best 0.8604 at C=0.5; statement baseline 0.8098; search 0.8420–0.8604.<br>**Test AUC:** Test 0.88153 exceeds validation 0.8604; no obvious overfitting gap, but undocumented preprocessing prevents leakage assessment.<br>**+** Clear regularization sweep and quantified improvement over the statement-only baseline.<br>**+** Explicitly reports full-training-data refitting for final predictions.<br>**−** Reads as an update rather than a standalone report: features, split size, and leakage controls are missing.<br>**−** No uncertainty, error analysis, or discussion of metadata shortcuts and validation-selection bias. |

## Leaderboards with post-competition submissions.

### Leaderboard 1: Predictive Performance (ROC-AUC)

| AUC Rank | User | AUC |
|:--:|:--|--:|
| 1 | Dean Abbott LLM | 0.96967 |
| 2 | Martin Szugat Submission #2 | 0.96649 |
| 3 | Timotej Giacomelli | 0.95547 |
| 4 | Matthias Göbel | 0.89830 |
| 5 | Dean Abbott | 0.89555 |
| 6 | whistleblower | 0.89388 |
| 7 | Nina 2 | 0.89024 |
| 8 | Sü Suri | 0.88153 |
| 9 | Nina | 0.88019 |
| 10 | Romina Mirshekar | 0.87862 |
| 11 | Martin Szugat Submission #1 | 0.87081 |
| 12 | Simcha | 0.86346 |

### Leaderboard 2: Analytical Quality (Report Review)

| Report Rank | User | AUC Rank | Comments |
|:--:|:--|:--:|:--|
| 1 | Timotej Giacomelli | 3 | **Approach:** Hybrid LLM, transformer, and classical ensemble<br>**Methods:** Opus few-shot scores dominate rank blending with Sonnet, fine-tuned RoBERTa, embedding classifiers, and classical text/metadata models.<br>**Validation:** Holdout AUC: Opus 0.9501; RoBERTa 0.8783; classical/transformer blend 0.8837; final 0.9557.<br>**Test AUC:** Test 0.95547 essentially matches validation 0.9557; excellent consistency, but shared public-data contamination could affect both.<br>**+** Comprehensive model comparisons, ablations, correlations, and transparent final blend construction.<br>**+** Explicit memorisation caveat and weight-sensitivity checks strengthen an exceptionally competitive result.<br>**−** Public fact-check contamination is acknowledged but not experimentally controlled.<br>**−** Many experiments and blend weights reuse one holdout; confidence intervals and source-disjoint evaluation are absent. |
| 2 | Dean Abbott LLM | 1 | **Approach:** Retrieval-augmented LLM with classical blending<br>**Methods:** Claude Opus with e5-retrieved labeled examples and speaker history; 90/10 blend with bagged logistic regression/LightGBM.<br>**Validation:** Evaluation AUC: classical 0.8730; retrieval LLM 0.9678; cross-validated blend 0.9677; zero-shot subset 0.9506.<br>**Test AUC:** Best test AUC 0.96967 closely matches validation 0.9677; consistency does not exclude shared pretraining contamination.<br>**+** Excellent hidden performance supported by retrieval ablation, subgroup results, uncertainty estimates, exact prompt, and cost accounting.<br>**+** Explicitly separates historical verdict recall from prospective detection and identifies contamination as the likely dominant advantage.<br>**−** No contamination-controlled evaluation establishes performance on genuinely new claims.<br>**−** Leave-one-out retrieval allows other evaluation labels as context; duplicate-group exclusion and independent-holdout validation are not demonstrated. |
| 3 | Matthias Göbel | 4 | **Approach:** Hybrid sparse features and frozen transformer embeddings<br>**Methods:** Joint logistic regression on word/character TF-IDF, encoded metadata, and weighted e5-small embeddings; cross-fitted alternatives evaluated.<br>**Validation:** Five-fold OOF AUC 0.8731; baseline 0.8663; temporal 0.8915; speaker-grouped 0.8584.<br>**Test AUC:** Test 0.89830 exceeds OOF 0.8731; temporal validation 0.8915 supports plausibility, with no obvious leakage-driven inflation.<br>**+** Extensive ablations, harder validation splits, and explicit correction of earlier experimental errors.<br>**+** Strong leakage controls and unusually candid treatment of selection bias, source priors, and uncertainty.<br>**−** Many configurations share the same folds; no untouched evaluation protects against model-selection optimism.<br>**−** Pretrained-model contamination remains untested; some next steps redundantly list completed experiments. |
| 4 | whistleblower | 6 | **Approach:** Hybrid transformer and classical ensemble<br>**Methods:** Equal blend of TF-IDF logistic regression and random forest using cross-fitted frozen-BERT classifier scores and source rates.<br>**Validation:** Five-fold mean AUC: logistic 0.8594; forest 0.8567; blend 0.8656, SD 0.0088.<br>**Test AUC:** Test 0.89388 exceeds mean validation 0.8656; nested grouping strengthens credibility despite the unexplained upward gap.<br>**+** Nested group cross-fitting carefully isolates supervised intermediate features and duplicate statements.<br>**+** Reports fold variability and consistent blend gains; removes training statements matching test inputs.<br>**−** No chronological or unseen-speaker evaluation tests dependence on source priors.<br>**−** Exploratory selection reuses folds; pretrained-model contamination and full reproduction settings receive limited discussion. |
| 5 | Dean Abbott | 5 | **Approach:** Classical bagged machine-learning ensemble<br>**Methods:** Bootstrap-bagged logistic regression and LightGBM using TF-IDF, SVD/NMF topics, metadata, cross-fitted target rates, and neighbor labels.<br>**Validation:** OOB-averaged AUC: logistic 0.8667; LightGBM 0.8596; final blend 0.8699.<br>**Test AUC:** Test 0.89555 exceeds OOB 0.8699; good generalization, but global text fitting makes OOB evaluation transductive.<br>**+** Extensive paired experiments, informative subgroup diagnostics, and unusually insightful shortcut analysis.<br>**+** Handles bootstrap duplicates explicitly and cross-fits supervised encodings.<br>**−** TF-IDF, SVD, and NMF fit globally on train/test text expose OOB inputs during preprocessing.<br>**−** Repeated OOB-guided experimentation introduces selection optimism; no source-disjoint or chronological validation. |
| 6 | Martin Szugat Submission #2 | 2 | **Approach:** Hybrid zero-shot LLM and classical ensemble<br>**Methods:** Equal blend of gateway LLM probabilities and browser-based TF-IDF logistic regression using metadata and source/time indicators.<br>**Validation:** Full holdout classical AUC 0.8798; 200-row subset: classical 0.8702, LLM 0.9739, blend 0.9726.<br>**Test AUC:** Test 0.96649 closely matches subset blend 0.9726; strong performance, but small-sample uncertainty and LLM contamination remain.<br>**+** Excellent hidden-test ranking and useful same-row comparison isolating the LLM contribution.<br>**+** Detailed classical feature engineering and explicit training-only vocabulary fitting.<br>**−** LLM identity, prompt, subset selection, and memorisation risks are undocumented.<br>**−** Conclusion incorrectly identifies the classical configuration as final; blending slightly underperforms the LLM on validation. |
| 7 | Nina 2 | 7 | **Approach:** Classical machine-learning ensemble<br>**Methods:** Equal-weight logistic-regression ensemble combining metadata-as-text TF-IDF with statement TF-IDF and one-hot categorical features.<br>**Validation:** Holdout ROC-AUC: statement 0.81189; metadata variants 0.85397–0.86177; ensemble 0.86462.<br>**Test AUC:** Test 0.89024 exceeds validation 0.86462; stronger hidden performance, though the gap is unexplained.<br>**+** Clear feature specifications and explicit training-fold preprocessing controls.<br>**+** Thoughtful discussion of source shortcuts, correlated records, and validation-selection bias.<br>**−** Identical report to submission 1 does not explain the changed test predictions or performance.<br>**−** One random holdout and no full-data refit limit evaluation strength and training efficiency. |
| 8 | Nina | 9 | **Approach:** Classical machine-learning ensemble<br>**Methods:** Equal-weight logistic-regression ensemble combining metadata-as-text TF-IDF with statement TF-IDF and one-hot categorical features.<br>**Validation:** Holdout ROC-AUC: statement 0.81189; metadata variants 0.85397–0.86177; ensemble 0.86462.<br>**Test AUC:** Test 0.88019 exceeds validation 0.86462 modestly; no performance-based evidence of harmful overfitting or leakage.<br>**+** Detailed, reproducible configurations with training-only preprocessing.<br>**+** Clearly distinguishes pattern recognition from verification and acknowledges selection optimism.<br>**−** Repeated selection on one random split leaves source overlap and temporal robustness unresolved.<br>**−** Final models use only 8,000 rows despite additional labeled data. |
| 9 | Romina Mirshekar | 10 | **Approach:** Classical machine learning<br>**Methods:** Regularized logistic regression on word/character TF-IDF and metadata, compared with a statement-only baseline.<br>**Validation:** Grouped holdout ROC-AUC: statement-only 0.8216; word/character features plus metadata 0.8557.<br>**Test AUC:** Test 0.87862 exceeds grouped validation 0.8557; compatible with sampling differences, without an obvious overfitting signal.<br>**+** Normalized-statement grouping prevents exact duplicate leakage across the validation boundary.<br>**+** Clear workflow, runtime comparison, and realistic interpretation of source shortcuts.<br>**−** Only one grouped split; unseen-speaker and chronological generalization remain untested.<br>**−** Regularization settings and detailed metadata encoding are omitted, limiting reproducibility. |
| 10 | Martin Szugat Submission #1 | 11 | **Approach:** Classical machine learning<br>**Methods:** Custom browser-based TF-IDF logistic regression using statement n-grams, metadata tokens, and simple structural features.<br>**Validation:** Holdout ROC-AUC: unigrams 0.7764; bigrams 0.7867; metadata/final 0.8619.<br>**Test AUC:** Test 0.87081 slightly exceeds validation 0.8619; consistent performance, without an obvious overfitting signal.<br>**+** Explicit fold-local preprocessing and reproducible implementation details.<br>**+** Useful ablations and coefficient interpretation; acknowledges unseen-speaker limitations.<br>**−** Single random holdout reused for model selection; no grouped or temporal evaluation.<br>**−** Source-related tokens may encode annotation shortcuts rather than factual accuracy. |
| 11 | Simcha | 12 | **Approach:** Hybrid lexical and transformer ensemble<br>**Methods:** Word/character TF-IDF and mean-pooled frozen DistilBERT embeddings; separate logistic regressions with validation-tuned blending.<br>**Validation:** ROC-AUC: TF-IDF 0.81379; embeddings 0.82128; weighted ensemble 0.83310.<br>**Test AUC:** Test 0.86346 exceeds validation 0.83310; improvement is plausible, but unspecified validation prevents a firm leakage assessment.<br>**+** Complementary lexical and semantic representations improve over both individual models.<br>**+** Concise component scores and explicit ensemble weights.<br>**−** Split construction, preprocessing isolation, and final fitting procedure are unspecified.<br>**−** No robustness analysis, uncertainty estimates, or discussion of ensemble-selection optimism. |
| 12 | Sü Suri | 8 | **Approach:** Classical machine learning<br>**Methods:** Metadata-enhanced logistic regression with regularization parameter C selected on a stratified validation split.<br>**Validation:** Best ROC-AUC 0.8604 at C=0.5; statement baseline 0.8098; tuning range 0.8420–0.8604.<br>**Test AUC:** Test 0.88153 exceeds validation 0.8604; plausible generalization, but sparse methodology prevents meaningful leakage verification.<br>**+** Clear regularization sweep demonstrates deterioration with weaker penalties.<br>**+** Quantifies metadata gain and confirms full-training-data refitting.<br>**−** Feature pipeline, split size, preprocessing isolation, tools, and implementation details are missing.<br>**−** Narrow tuning summary lacks error analysis, leakage discussion, and validation uncertainty. |



## Students' Leaderbords.

### Leaderboard 1: Predictive Performance (ROC-AUC)

| AUC Rank | User | AUC |
|:--:|:--|--:|
| 1 | Dmytro Khoptii | 0.89721 |
| 2 | Volodymyr Havryliak | 0.89667 |
| 3 | Romana Mutsak | 0.89531 |
| 4 | Yuliana Zimirska | 0.89306 |
| 5 | Loskutova Anastasiia | 0.88591 |
| 6 | Yan Pekarskyi | 0.88329 |
| 7 | Золочівська А. | 0.88240 |
| 8 | Vitaliy Vasiuk(FEI-42) | 0.87971 |

### Leaderboard 2: Analytical Quality (Report Review)

| Report Rank | User | AUC Rank | Comments |
|:--:|:--|:--:|:--|
| 1 | Dmytro Khoptii | 1 | **Approach:** Hybrid classical ensemble with frozen transformer features<br>**Methods:** Rank-averaged logistic regression, CatBoost and two LightGBM models; nested target encoding, stacked scores and RoBERTa embeddings.<br>**Validation:** Five-fold OOF blend AUC 0.8716; fold standard deviation approximately 0.003; metadata LR baseline 0.8589.<br>**Test AUC:** Best test AUC 0.89721 exceeds OOF by 0.0256; encouraging, though the uplift exceeds reported fold variability.<br>**+** Duplicate-grouped outer CV, nested supervised features and explicit fold-local preprocessing provide strong validation discipline.<br>**+** Careful embedding comparisons, source-bias analysis and honest distinction between ranking scores and calibrated probabilities.<br>**−** Blend selection reuses OOF results, leaving modest selection optimism despite fixed equal weights.<br>**−** No temporal robustness evaluation; small embedding gains remain uncertain without paired uncertainty estimates. |
| 2 | Romana Mutsak | 3 | **Approach:** Classical machine-learning probability ensemble<br>**Methods:** TF-IDF logistic regression blended with LightGBM using nested target encodings, stacked text scores and static word vectors.<br>**Validation:** Five-fold ensemble AUC 0.870 ± 0.005; LR 0.865; LightGBM 0.863; forward-time holdout 0.891.<br>**Test AUC:** Test 0.89531 exceeds random CV by 0.0253; no observed overfitting, but stronger test performance cannot certify leakage absence.<br>**+** Strong subgroup error analysis, forward-time evaluation and explicit political-bias discussion.<br>**+** Clearly explains complementary learners and nested generation of label-derived features.<br>**−** Same-fold regularisation selection introduces optimism; calling it negligible is not empirically established.<br>**−** No duplicate-grouped validation or uncertainty estimates for subgroup comparisons. |
| 3 | Volodymyr Havryliak | 2 | **Approach:** Hybrid transformer and classical machine-learning ensemble<br>**Methods:** DeBERTa late fusion, DistilBERT, metadata boosting, TF-IDF linear models, temporal target encoding and logistic stacking.<br>**Validation:** Stack diagnostic AUC 0.8781; strongest single-model OOF 0.8749; expected test 0.873–0.878.<br>**Test AUC:** Test 0.89667 exceeds diagnostic validation by 0.0186; strong generalisation, but neither validates claimed bounds nor rules out leakage.<br>**+** Extensive architectural details, fold results, comparisons and explicit acknowledgement of stacking optimism.<br>**+** Thoughtful same-date exclusion and shuffled-label diagnostics for target-derived features.<br>**−** Reused base OOF predictions lack fully nested stack evaluation; asserted upper and lower bounds are unjustified.<br>**−** Shuffle results omit transformer learners despite claiming full-pipeline testing; chance performance cannot establish universal leakage absence. |
| 4 | Yuliana Zimirska | 4 | **Approach:** Classical machine-learning rank ensemble<br>**Methods:** TF-IDF metadata logistic regression and histogram gradient boosting with nested target encoding, SVD and stacked text scores.<br>**Validation:** Five-fold blend AUC 0.8654 ± 0.0038; temporal holdout 0.9290; individual models 0.8578 and 0.8609.<br>**Test AUC:** Test 0.89306 exceeds random CV by 0.0277; temporal 0.9290 reflects a different evaluation distribution, not direct confirmation.<br>**+** Explicit nested construction of supervised features and clear distinction between ranks and probabilities.<br>**+** Useful baselines and thoughtful discussion of source shortcuts and unexpectedly easy recent-period validation.<br>**−** Duplicate statements are identified but not grouped during validation.<br>**−** No boosting-input ablations or multi-seed checks; quoted test sampling uncertainty lacks supporting calculation. |
| 5 | Loskutova Anastasiia | 5 | **Approach:** Classical supervised machine learning<br>**Methods:** Multi-field word and character TF-IDF, sparse metadata tokens and regularised logistic regression.<br>**Validation:** Full-model holdout AUC 0.8705; five-fold CV 0.8667 ± 0.0032; baseline holdout 0.8117.<br>**Test AUC:** Test 0.88591 exceeds CV by 0.0192; no performance collapse, though sampling variability and selection optimism remain.<br>**+** Useful feature-block ablations and coefficient interpretation distinguish source priors from factual reasoning.<br>**+** Fold-local preprocessing and candid disclosure of hyperparameter-selection reuse.<br>**−** No duplicate-grouped or temporal validation to assess robustness beyond random splits.<br>**−** Claims that avoiding target encoding eliminates target leakage are broader than the evidence supports. |
| 6 | Золочівська А. | 7 | **Approach:** Classical supervised machine learning<br>**Methods:** Word and character TF-IDF with contextual metadata; L2-regularised logistic regression.<br>**Validation:** Stratified holdout: ROC-AUC 0.8560; accuracy 0.7700.<br>**Test AUC:** Test 0.8824 exceeds validation by 0.0264; no observed overfitting, but one holdout cannot establish leakage absence.<br>**+** Clear, reproducible pipeline with explicitly training-only vectoriser fitting.<br>**+** Appropriately uses positive-class probabilities and explains the evaluation metric.<br>**−** Single split; no cross-validation, ablations, uncertainty estimates or error analysis.<br>**−** Limited discussion of source shortcuts, duplicate statements and generalisation beyond this dataset. |
| 7 | Vitaliy Vasiuk(FEI-42) | 8 | **Approach:** Hybrid pretrained feature extraction and classical machine learning<br>**Methods:** XGBoost combines TF-IDF, MiniLM embeddings, engineered metadata, temporal speaker history and LLM-derived linguistic features.<br>**Validation:** Selected model: CV AUC 0.861, holdout 0.873; scratch transformer validation 0.848, holdout 0.838.<br>**Test AUC:** Test 0.87971 is 0.0067 above selected holdout; broadly consistent, although holdout-based model selection introduces optimism.<br>**+** Creative feature engineering with substantial ablations and informative negative transformer results.<br>**+** Acknowledges small model differences, temporal robustness limitations and restricted extraction evidence.<br>**−** Reports 6–7 hours of work despite the 60-minute competition budget.<br>**−** History-generation boundaries across CV folds remain unclear; chronological exclusion alone cannot prevent cross-fold label leakage. |
| 8 | Yan Pekarskyi | 6 | **Approach:** Classical machine-learning ensemble<br>**Methods:** Multi-field TF-IDF, smoothed target encoding, logistic regression, Complement Naive Bayes and log-loss SGD blending.<br>**Validation:** not reported<br>**Test AUC:** Test 0.88329 is competitive, but absent validation scores prevent assessing generalisation gaps or validation inflation.<br>**+** Detailed data profiling identifies strong source-label associations and train–test overlap.<br>**+** Documents model settings and submission integrity checks.<br>**−** OOF target-encoding nesting and vectoriser fitting boundaries are insufficiently specified to substantiate zero-leakage claims.<br>**−** Claims calibration without calibration metrics or a documented calibration procedure; probability histograms do not establish it. |
