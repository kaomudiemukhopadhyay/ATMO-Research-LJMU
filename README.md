# MSc Data Science Dissertation

## Liverpool John Moores University

### Research Title

Adaptive Trust-Aware Multi-Agent Orchestration for Confidence-Guided Clarification and Human Escalation in Multilingual Customer Support Using Large Language Models

### Researcher Information

| Information | Details |
|---|---|
| Researcher | Kaomudie Mukhopadhyay |
| Programme | MSc Data Science |
| University | Liverpool John Moores University |
| Academic Year | 2026 |
| Research Domain | Natural Language Processing |
| Research Area | Large Language Models and Multilingual Customer Support |
| Research Approach | Quantitative and Experimental |

## 1. Research Abstract

This research investigates the proposed Adaptive Trust-Aware Multi-Agent Orchestrator (ATMO) for multilingual customer-support systems using Large Language Models (LLMs).

The research examines whether available trust-related signals can support decisions about direct answering, clarification, specialist assistance and recommendations for human support.

The proposed framework considers six trust signals: calibrated confidence, retrieval quality, dialogue quality, sentiment stability, cross-lingual consistency and conversation context quality.

As no evaluated interaction contained all six native signals together, I conducted dataset-specific experiments using available signal combinations.

The primary held-out routing evaluation achieved macro-F1 scores of 0.6282 on Bitext and 0.3460 on MAIA-DQE, compared with 0.6176 and 0.2731 for static rules respectively.

The improvement on Bitext was statistically uncertain, while the MAIA-DQE comparison favoured ATMO within the defined proxy evaluation.

However, human-support recall on MAIA-DQE remained limited at 4.65%, and the supplementary response comparison did not establish improved answer correctness.

The findings provide evidence about the benefits and limitations of adaptive trust-aware routing. They do not establish the reliability of a complete six-signal architecture or live customer-support escalation.

## 2. Research Background

Large Language Models can support automated customer-service interactions by understanding enquiries and generating natural-language responses.

However, fluent responses do not necessarily establish factual correctness, adequate evidence or appropriate customer-support decisions.

Customer-support systems must also recognise situations where additional information, specialist assistance or human intervention may be required.

This research investigates how complementary trust-related information can support these decisions.

## 3. Problem Statement

LLM-based customer-support systems may experience the following limitations:

- Unsupported or incorrect responses.
- Unreliable confidence estimates.
- Insufficient retrieval evidence.
- Incorrect interpretation of customer intent.
- Inconsistent information across language settings.
- Loss of relevant conversation context.
- Inappropriate clarification and escalation decisions.

The research examines whether adaptive trust-aware routing can address aspects of these limitations within defined experimental conditions.

## 4. Research Gap

Existing research investigates confidence calibration, retrieval-augmented generation, hallucination verification, dialogue quality, multilingual consistency and conversation context preservation.

This research investigates how complementary trust-related signals can contribute to an adaptive decision mechanism for multilingual customer-support interactions.

The proposed framework considers not only whether a response can be generated, but also whether the available information supports direct answering, clarification, specialist assistance or a recommendation for human support.

## 5. Research Aim

The aim of this research is to develop and evaluate the proposed Adaptive Trust-Aware Multi-Agent Orchestrator (ATMO) for LLM-based customer-support systems, using a Dynamic Trust Score (DTS) to support trust-aware and context-sensitive decisions about whether to respond directly, seek clarification, involve a specialist agent, or recommend human support across multilingual and cross-lingual interactions.

## 6. Research Objectives

### Objective 1

To investigate the reliability and limitations of specialised components for customer-intent identification, evidence retrieval, response generation, hallucination verification, dialogue and sentiment assessment, and cross-lingual consistency checking, using the available component-level evaluation measures.

### Objective 2

To determine how calibrated confidence, retrieval quality, dialogue quality, sentiment stability, cross-lingual consistency and conversation context quality can contribute to a Dynamic Trust Score, and to examine the relationship between available trust scores and defined reference outcomes.

### Objective 3

To assess the effectiveness of DTS-based adaptive routing in distinguishing between direct responses, clarification, specialist transfer and recommendations for human support, using routing performance, answer coverage, conditional proxy risk and context-preservation evidence.

### Objective 4

To evaluate the proposed ATMO framework against single-LLM, RAG-based, static multi-agent and confidence-based escalation approaches using response accuracy, hallucination rate, Expected Calibration Error (ECE), routing performance, context preservation, cross-lingual consistency, escalation performance and computational efficiency, within the available comparative evaluation conditions.

### Objective 5

To identify the contribution of individual trust signals and assess the robustness of ATMO across the selected languages and datasets through ablation experiments, sensitivity analysis and structured error analysis.

The objectives retain the research direction of the original proposal. Their inclusion does not imply that every proposed component or comparison was fully established.

## 7. Research Questions

### RQ1

To what extent does the proposed ATMO framework improve the reliability of LLM-based customer-support responses compared with a single LLM, an LLM with RAG, a static multi-agent system, and a confidence-based escalation approach?

### RQ2

How effectively can the Dynamic Trust Score help ATMO determine whether a customer interaction should receive a direct response, require clarification, be transferred to a specialist agent, or be recommended for human support?

### RQ3

Which trust-related factors, including calibrated confidence, retrieval quality, dialogue quality, sentiment stability, cross-lingual consistency, and conversation context quality, have the greatest influence on ATMO's overall performance?

### RQ4

How does ATMO's performance vary across different language settings in terms of response accuracy, hallucination rate, confidence calibration, cross-lingual consistency, and conversation context preservation?

## 8. Proposed ATMO Framework

![Proposed ATMO 14-stage architecture](assets/ATMO_Proposed_Architecture.png)

Figure: Proposed ATMO 14-stage architecture summary.

Source: Research proposal, Figure 1 and Section 7.3.

The figure represents the proposed research design rather than evidence of complete implementation. The completed experiments evaluate available trust signals under dataset-specific conditions.


The proposed framework considers six complementary trust signals and four possible routing actions.

### 8.1 Trust Signals

| Symbol | Trust Signal |
|---|---|
| C | Calibrated Confidence |
| RQ | Retrieval Quality |
| DQ | Dialogue Quality |
| SS | Sentiment Stability |
| CLC | Cross-Lingual Consistency |
| CQ | Conversation Context Quality |

### 8.2 Dynamic Trust Score

The Dynamic Trust Score combines available trust-related information to support adaptive routing decisions.

The proposed framework contains six trust signals. However, the completed native DTS records do not contain an interaction with all six native signals available together.

The primary routing experiments therefore use dataset-specific combinations of available signals.

### 8.3 Implemented Signal Coverage

| Dataset | Available Signals | Evaluation |
|---|---|---|
| Bitext | C and RQ | Held-out routing evaluation |
| MAIA-DQE | DQ and SS | Held-out routing evaluation |
| Multi2WOZ | CLC and CQ | Separate consistency, context and trust-score analyses |

Multi2WOZ does not constitute a third held-out four-action routing experiment.

### 8.4 Routing Actions

| Action | Description |
|---|---|
| ANSWER | Provide a direct response |
| CLARIFY | Request additional information |
| SPECIALIST | Recommend specialist assistance |
| HUMAN | Recommend human support |

These actions represent experimental routing decisions rather than verified live transfers.

## 9. Research Datasets and Provenance

Three primary datasets were selected because they provide complementary information about customer-support reliability.

### 9.1 Bitext Customer Support Dataset

Language: English.

Research applications:

- Calibrated intent confidence.
- Retrieval quality.
- Trust-aware routing evaluation.

Dataset source:

https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset

The dataset source identifies its licence as CDLA-Sharing-1.0.

### 9.2 MAIA-DQE

MAIA-DQE provides customer-support dialogues with dialogue-quality and emotion annotations.

Evaluated customer-language settings:

- German.
- Brazilian Portuguese.
- European Portuguese.

Research applications:

- Dialogue quality.
- Sentiment stability.
- Trust-aware routing evaluation.

Dataset source:

https://github.com/johndmendonca/MAIA-DQE

Reuse and redistribution remain subject to the applicable source terms.

### 9.3 Multi2WOZ

Multi2WOZ provides multilingual task-oriented dialogue data.

Evaluated cross-lingual input settings:

- English reference inputs.
- German.
- Russian.
- Chinese.
- Arabic.

Research applications:

- Cross-lingual consistency.
- Conversation context quality.
- Trust-score behaviour.
- Signal-availability analysis.

The cross-lingual response experiment compares English replies generated from equivalent inputs in different languages.

It does not establish response-generation quality in all five languages.

Dataset source:

https://github.com/umanlp/Multi2WOZ

The repository identifies an MIT licence. Its applicability to individual dataset materials must be considered separately.

### 9.4 Supporting Dataset: MultiWOZ 2.1

MultiWOZ 2.1 was used as a supporting source of English task-oriented dialogue information.

Dataset DOI:

https://doi.org/10.17863/CAM.41572

Repository:

https://github.com/budzianowski/multiwoz

The datasets are complementary rather than directly interchangeable. Their different annotations and interaction structures determine which trust signals can be evaluated.

## 10. Research Methodology

The research follows a quantitative and experimental approach supported by structured error analysis.

The research workflow includes:

1. Dataset preparation and validation.
2. Exploratory data analysis.
3. Group-aware data preparation and validation.
4. Trust signal development.
5. Confidence calibration.
6. Dynamic Trust Score development.
7. Validation-based routing setting selection.
8. Freezing primary experimental settings.
9. Held-out test evaluation.
10. Baseline comparison.
11. Ablation and sensitivity analysis.
12. Supplementary response and language evaluation.
13. Structured error analysis.
14. Research integrity and reproducibility checks.

Primary routing settings were selected using validation data and frozen before held-out evaluation.

This separation reduces the risk of selecting experimental settings based on held-out results.

## 11. Experimental Population

### 11.1 Scored Routing Observations

| Dataset | Validation | Held-out Test |
|---|---:|---:|
| Bitext | 3,958 | 4,029 |
| MAIA-DQE | 475 | 922 |
| Total | 4,433 | 4,951 |

### 11.2 Excluded MAIA-DQE Observations

| Evaluation Split | Excluded Observations |
|---|---:|
| Validation | 56 |
| Held-out Test | 123 |
| Total | 179 |

The 179 observations were excluded from scored routing evaluation because the reference rubric did not determine an action.

These observations were retained in the research records.

The counts describe scored routing populations rather than the complete sizes of the original datasets.

## 12. Comparative Experimental Design

The original proposal identified four architecture-level comparison approaches:

- Single LLM.
- LLM with Retrieval-Augmented Generation.
- Static multi-agent system.
- Confidence-based escalation.

The completed research includes a supplementary English development response experiment and a separate held-out routing policy comparison.

The held-out routing policies are:

- Always Answer.
- Static Rules.
- Trust-or-Escalate-style policy.
- ATMO.

Static routing rules are not equivalent to a complete static multi-agent architecture.

A complete matched end-to-end comparison of all proposed architectures was not established.

## 13. Evaluation Measures

The research uses evaluation measures appropriate to the available experimental components.

- Precision.
- Recall.
- F1 score.
- Macro-F1.
- Routing agreement.
- Answer coverage.
- Conditional proxy risk.
- Expected Calibration Error.
- Brier score.
- Area Under the Receiver Operating Characteristic Curve.
- Spearman correlation.
- Structured error analysis.

These measures examine different aspects of performance and should not be interpreted as interchangeable indicators of reliability.

## 14. Experimental Results

### 14.1 Held-out Four-Action Routing Results

| Dataset | Policy | Macro-F1 | Agreement | Answer Coverage | Conditional Proxy Risk |
|---|---|---:|---:|---:|---:|
| Bitext | Always Answer | 0.1588 | 46.56% | 100.00% | 53.44% |
| Bitext | Static Rules | 0.6176 | 73.57% | 49.24% | 21.52% |
| Bitext | Trust-or-Escalate | 0.1948 | 37.35% | 52.54% | 31.88% |
| Bitext | ATMO | 0.6282 | 73.27% | 50.98% | 22.25% |
| MAIA-DQE | Always Answer | 0.2158 | 75.92% | 100.00% | 24.08% |
| MAIA-DQE | Static Rules | 0.2731 | 68.98% | 80.48% | 16.98% |
| MAIA-DQE | Trust-or-Escalate | 0.2928 | 71.91% | 81.67% | 17.26% |
| MAIA-DQE | ATMO | 0.3460 | 62.26% | 60.74% | 9.82% |

Source: Dissertation, Section 5.4.1, Table 23.

### 14.2 Human-Support Routing

| Dataset | Reference HUMAN Cases | Correctly Identified | Recall |
|---|---:|---:|---:|
| Bitext | 302 | 251 | 83.11% |
| MAIA-DQE | 86 | 4 | 4.65% |

Source: Dissertation, Section 5.4.2, Table 24.

The MAIA-DQE result shows that ATMO missed 82 of the 86 reference HUMAN cases.

This is an important limitation of the evaluated routing policy.

### 14.3 Confidence Calibration

The held-out intent calibration experiment achieved an Expected Calibration Error of 0.0192.

This result describes calibrated intent confidence rather than factual confidence in generated customer-support responses.

## 15. Results and Discussion

ATMO achieved the highest observed macro-F1 among the evaluated routing policies on both held-out datasets.

The macro-F1 difference between ATMO and Static Rules was 0.0106 on Bitext and 0.0729 on MAIA-DQE.

The Bitext difference was statistically uncertain. The MAIA-DQE difference favoured ATMO within the defined proxy evaluation.

However, higher macro-F1 did not necessarily correspond to higher overall routing agreement.

ATMO reduced conditional proxy risk compared with Always Answer on both datasets. Static Rules achieved slightly lower conditional proxy risk than ATMO on Bitext.

Conditional proxy risk measures disagreement with reference routing actions among cases selected for direct answering.

It is not a measured factual error rate, hallucination rate or customer harm rate.

The findings demonstrate a trade-off between routing performance, direct-answer coverage and conditional proxy risk.

The supplementary response comparison did not establish improved answer correctness.

Cross-lingual agreement varied across input-language settings, and the context-quality assessment examined simulated information-retention conditions.

These results do not establish universal superiority or production-level reliability.

## 16. Supplementary Research Investigations

The supplementary research includes:

- English development response comparison.
- Cross-lingual consistency analysis.
- Conversation context quality analysis.
- Native-signal ablation experiments.
- Routing sensitivity analysis.
- Structured error analysis.
- Research integrity and reproducibility checks.

The ablation experiments examine the contribution of available native signals.

They do not establish the relative importance of all six signals within a jointly evaluated architecture.

## 17. Research Contribution

The research contributes experimental evidence about the benefits and limitations of combining available trust-related signals for customer-support routing.

The study brings together confidence, retrieval, dialogue, sentiment, cross-lingual and context-related investigations within a common research direction.

The findings demonstrate why customer-support routing should be evaluated using multiple measures rather than relying only on model confidence or overall agreement.

The research supports further investigation of adaptive trust-aware routing while identifying important limitations in human-support recommendations, response reliability and joint signal evaluation.

## 18. Research Notebook Structure

### 18.1 Main Research Notebooks

| Notebook | Research Purpose |
|---|---|
| [ATMO_01_Data.ipynb](notebooks/ATMO_01_Data.ipynb) | Data preparation and validation |
| [ATMO_02_Signals.ipynb](notebooks/ATMO_02_Signals.ipynb) | Trust signal development |
| [ATMO_03_DTS_Routing.ipynb](notebooks/ATMO_03_DTS_Routing.ipynb) | Dynamic Trust Score and routing |
| [ATMO_04_Test_Evaluation.ipynb](notebooks/ATMO_04_Test_Evaluation.ipynb) | Held-out test evaluation |
| [ATMO_05_Research_Corrections.ipynb](notebooks/ATMO_05_Research_Corrections.ipynb) | Research corrections and supplementary validation |
| [ATMO_06_Reproducibility_Audit.ipynb](notebooks/ATMO_06_Reproducibility_Audit.ipynb) | Reproducibility and research integrity checks |
| [ATMO_07_Supplementary_EDA.ipynb](notebooks/ATMO_07_Supplementary_EDA.ipynb) | Supplementary exploratory data analysis |

### 18.2 Additional Reproducibility Notebooks

| Notebook | Research Purpose |
|---|---|
| [ATMO_03_DTS_Routing_Run_All.ipynb](reproducibility/ATMO_03_DTS_Routing_Run_All.ipynb) | Consolidated routing workflow |
| [ATMO_07_Reproducibility_Test.ipynb](reproducibility/ATMO_07_Reproducibility_Test.ipynb) | Supplementary reproducibility checks |

## 19. Research Evidence Inventory

The prepared local research package contains the following notebook evidence.

| Research Evidence | Count |
|---|---:|
| Main research notebooks | 7 |
| Additional reproducibility notebooks | 2 |
| Total notebooks | 9 |
| Total notebook cells | 210 |
| Code cells | 189 |
| Markdown cells | 21 |
| Code cells containing saved outputs | 186 |
| Saved output entries | 388 |
| Saved images | 63 |

The prepared notebook copies retain the original cell source text, Markdown and saved research outputs.

The inventory describes the prepared local package. Public distribution remains subject to applicable dataset and resource terms.

## 20. Research Tools and Execution Environment

The research was developed using Python and Google Colab.

### Language Model

Qwen/Qwen2.5-1.5B-Instruct.

### Embedding Model

intfloat/multilingual-e5-small.

### Research Libraries and Methods

- PyTorch.
- Hugging Face Transformers.
- Sentence Transformers.
- Scikit-learn.
- Logistic regression.
- FAISS.
- NumPy.
- Pandas.

The principal GPU experiments used four-bit NF4 quantisation with float16 computation.

The foundation language model was not QLoRA fine-tuned.

Separate supervised logistic-regression models were fitted using representations or derived features.

CPU and GPU execution were used according to the requirements of each research stage.

Some notebooks depend on previously generated data, cached model outputs and intermediate research artefacts.

Local paths may require adjustment before execution.

The requirements file records research dependencies but is not a fully locked environment specification.

## 21. Supporting Research Documentation

- [Dataset Sources and Licences](documentation/DATASET_SOURCES_AND_LICENCES.txt)
- [Annotation Provenance Register](documentation/ATMO_ANNOTATION_PROVENANCE_REGISTER.csv)
- [Execution Environment](reproducibility/EXECUTION_ENVIRONMENT.txt)
- [Python Requirements](reproducibility/requirements.txt)

These documents provide supporting information about dataset provenance, research dependencies, annotation records and execution conditions.

## 22. Reproducibility and Research Integrity

The main notebooks should be reviewed in their numbered order.

The research records document dataset preparation, experimental settings, validation procedures, frozen routing settings, supplementary corrections, annotation provenance and archived research outputs.

Selected archived calculations were reproduced.

However, independent reconstruction of all research scores was not established.

Independent clean-runtime end-to-end reproduction has not been established.

Saved notebook outputs support academic review but do not independently prove that every experiment can be reproduced from a new execution environment.

## 23. Research Limitations

The findings must be interpreted within the following limitations:

- Dataset-specific trust signal availability.
- No interaction with all six native signals available together.
- No joint six-signal held-out routing evaluation.
- Proxy routing reference actions rather than genuine human intervention records.
- Partial dependence between some reference criteria and trust-related information.
- Limited human-support recall on MAIA-DQE.
- Limited response-level comparative evaluation.
- No established improvement in generated-answer correctness.
- No complete matched end-to-end comparison of all proposed architectures.
- Cross-lingual agreement does not establish factual correctness.
- Simulated context-retention conditions rather than live customer-support handover.
- No established Component Synergy Score.
- No verified live specialist or human transfer.
- No established production-level safety.
- No independent clean-runtime end-to-end reproduction.

## 24. Future Research

Future research could investigate:

1. Joint evaluation of all six trust signals within the same interaction population.
2. Independent and human-validated routing reference actions.
3. Stronger criteria for recommending human support.
4. Larger matched multilingual response evaluations.
5. More comprehensive architecture-level comparisons.
6. Independent factual verification of generated responses.
7. Realistic conversation context and handover evaluation.
8. Computational efficiency and deployment feasibility.
9. Independent end-to-end reproducibility.

## 25. Conclusion

This research investigated the proposed ATMO framework for trust-aware customer-support routing using Large Language Models.

The dataset-specific experiments demonstrate that combining available trust-related signals can improve macro-F1 relative to the evaluated routing comparators under some conditions.

However, the findings also identify important limitations in human-support recall, generated-answer correctness, joint signal availability and independent reproducibility.

The research therefore provides a foundation for further investigation rather than evidence of a complete production-ready customer-support system.

The accompanying dissertation provides the full interpretation of the research findings, methodological decisions and limitations.

## 26. Academic Purpose and Dataset Usage

This repository supports the academic evaluation of my MSc Data Science dissertation at Liverpool John Moores University.

Third-party datasets, models, publications and research resources remain subject to their respective terms and licences.

Public availability does not necessarily grant unrestricted redistribution permission.

No additional licence is asserted for third-party research materials through this README.

Dataset sources and applicable usage information are recorded in the supporting research documentation.

## 27. Suggested Academic Citation

Mukhopadhyay, K. (2026). Adaptive Trust-Aware Multi-Agent Orchestration for Confidence-Guided Clarification and Human Escalation in Multilingual Customer Support Using Large Language Models. MSc Data Science dissertation, Liverpool John Moores University.

Kaomudie Mukhopadhyay

MSc Data Science

Liverpool John Moores University

2026


## 28. Historical Research and Development Archive

The repository also includes an additional historical research notebook:

[ATMO_00_Historical_Research_and_Development.ipynb](historical/ATMO_00_Historical_Research_and_Development.ipynb)

This notebook records earlier stages of my research, including exploratory experiments, methodological development, preliminary investigations and research decisions.

It is retained to support research transparency and provide a record of how the research developed.

The historical notebook should not be treated as the primary source of final experimental findings. The final research notebooks and accompanying dissertation provide the main evidence for the reported results.

### Notebook inventory

| Research component | Notebooks |
|---|---:|
| Final research notebooks | 7 |
| Reproducibility notebooks | 2 |
| Historical research notebook | 1 |
| Total | 10 |

The ten notebooks contain 557 cells, including 505 code cells and 52 Markdown cells, with 727 saved outputs.

All notebooks have been preserved in their original form, including their saved outputs, code, comments and metadata. File integrity has been checked using exact file sizes and SHA-256 hash comparisons.
