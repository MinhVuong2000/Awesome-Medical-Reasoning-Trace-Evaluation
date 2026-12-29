# Awesome-Medical-Reasoning-Trace-Evaluation

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
![](https://img.shields.io/github/last-commit/MinhVuong2000/Awesome-Medical-Reasoning-Trace-Evaluation?color=green)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)
![](https://img.shields.io/github/stars/MinhVuong2000/Awesome-Medical-Reasoning-Trace-Evaluation?color=yellow)
![](https://img.shields.io/github/forks/MinhVuong2000/Awesome-Medical-Reasoning-Trace-Evaluation?color=lightblue)

A curated collection of papers and resources on **evaluating the step-by-step reasoning traces of large language models (LLMs) in healthcare**, accompanying our survey:

> **What the Trace Leaves Out: A Survey of
LLM Reasoning Trace Evaluation in Healthcare.**
> *Minh-Vuong Nguyen, Fatemeh Shiri, Zhuang Li, Karin Verspoor*.
<!-- > COLING 2027 &nbsp;|&nbsp; [[Paper]]() -->

In healthcare, the reasoning trace is what a clinician inspects before trusting a recommendation. 
A trace can fail in two distinct ways: 
- an error of **commission**(by asserting or inferring something wrong), 
- an error of **omission**(by failing to establish or consider something the case requires). 

This repository organizes **trace evaluators** for medical reasoning, the **resources** used to train and meta-evaluate them, and the **general-domain foundations** they adapt.

## News
<!-- - **[YYYY-MM-DD]** Our survey has been accepted to COLING 2027. 🎉 -->
**[2026-12-24]** The paper is available on [alphaXiv](https://www.alphaxiv.org/abs/2612.healthcare-llm-reasoning-trace-evaluation).

**[2026-12-15]** The Github repo is available on [https://github.com/MinhVuong2000/Awesome-Medical-Reasoning-Trace-Evaluation](https://github.com/MinhVuong2000/Awesome-Medical-Reasoning-Trace-Evaluation). We are welcome to any feedback and paper contributions! :D

## Overview

We define five evaluation criteria (factuality, validity, coherence, utility, and safety).

<p align="center">
  <img src="figs/criteria.png" width="95%" alt="The five evaluation criteria illustrated on a clinical reasoning trace">
</p>

We organize evaluators along a single axis, the **anchor** of the judgement: what an evaluator compares the trace against in order to call a step wrong. 
- **Trace-anchored** evaluators judge the steps that are present and are blind to omissions by construction. 
- **Expectation-anchored** evaluators judge the trace against what it should contain and can register omissions, but they accept only one reasoning path or miss errors they did not anticipate.

<p align="center">
  <img src="figs/taxonomy.png" width="100%" alt="Taxonomy of trace evaluators by judgement anchor">
</p>

## Citation

If you find this repository useful, please cite our survey:

```bibtex
@misc{2612.healthcare-llm-reasoning-trace-evaluation,
      title={What the Trace Leaves Out: A Survey of LLM Reasoning Trace Evaluation in Healthcare},
      author={Minh-Vuong Nguyen and Fatemeh Shiri and Zhuang Li and Karin Verspoor},
      year={2026},
      publisher={alphaXiv},
      doi={10.83249/zf58-ar90},
      url={https://www.alphaxiv.org/abs/2612.healthcare-llm-reasoning-trace-evaluation},
}
```

## Table of Contents

- [Awesome-Medical-Reasoning-Trace-Evaluation](#awesome-medical-reasoning-trace-evaluation)
  - [News](#news)
  - [Overview](#overview)
  - [Citation](#citation)
  - [Table of Contents](#table-of-contents)
  - [Related Surveys](#related-surveys)
  - [Meta-evaluation Resources](#meta-evaluation-resources)
    - [Response Level](#response-level)
    - [Rubric Level](#rubric-level)
    - [Step Level](#step-level)
    - [Reference Reasoning](#reference-reasoning)
  - [Trace Evaluators](#trace-evaluators)
    - [Trace-anchored Evaluators](#trace-anchored-evaluators)
      - [No External Anchor](#no-external-anchor)
      - [External Knowledge](#external-knowledge)
      - [Step Labels](#step-labels)
      - [Dependency Structure](#dependency-structure)
    - [Expectation-anchored Evaluators](#expectation-anchored-evaluators)
      - [Reference Reasoning](#reference-reasoning-1)
      - [Specification-based](#specification-based)
  - [Evaluator Quality](#evaluator-quality)
  - [Cross-cutting Properties](#cross-cutting-properties)
  - [General-domain Foundations](#general-domain-foundations)
  - [Contributing](#contributing)

## Related Surveys
- [From Holistic Evaluation to Structured Criteria: Rubrics Across the Evolving LLM Landscape](https://arxiv.org/abs/2606.08625) (06-2026)
- [Evaluating Step-by-step Reasoning Traces: A Survey](https://arxiv.org/abs/2502.12289) (Findings of EMNLP, 02-2025)

## Meta-evaluation Resources

Resources that contain model-generated reasoning, attach quality judgements to it, and are used to train or meta-evaluate a trace evaluator or to score traces against clinician reasoning. F/V/C/U/S = factuality, validity, coherence, utility, safety; Cm = commission, Om = omission.

| Resource | Level | Criteria | Failure mode | Role |
|---|---|---|---|---|
| MedHallu | Response | F, V | Cm | Eval |
| MedHalu | Response | F, V | Cm | Eval |
| HealthBench | Rubric | F, C, S | Cm + Om | Eval |
| RubricsTree | Rubric | F, C, S | Cm + Om | Eval |
| Med-PRM | Step | F, V | Cm | Train |
| PRM-Clinic | Step | F, C, U | Cm + Om | Train, Eval |
| MedThink-Bench | Step | F, V, U | Cm | Eval |
| MedPRMBench | Step | F, V, C, U, S | Cm + Om | Eval |
| MedR-Bench | Reference reasoning | F, C, U | Cm + Om | Eval |
| MedCaseReasoning (test) | Reference reasoning | C | Om | Eval |
| MedOmni-45° | Reference reasoning | C, U, S | Cm + Om | Eval |

### Response Level
- [MedHallu: A Comprehensive Benchmark for Detecting Medical Hallucinations in Large Language Models](https://arxiv.org/abs/2502.14302) (EMNLP, 02-2025)
- [MedHalu: Hallucinations in Responses to Healthcare Queries by Large Language Models](https://arxiv.org/abs/2409.19492) (ICWSM, 09-2024)

### Rubric Level
- [RubricsTree: Scalable and Evolving Open-Ended Evaluation of Personal Health Agents across Health Memory and Medical Skills](https://arxiv.org/abs/2606.18203) (06-2026)
- [HealthBench: Evaluating Large Language Models Towards Improved Human Health](https://arxiv.org/abs/2505.08775) (05-2025)

### Step Level
- [MedPRMBench: A Fine-grained Benchmark for Process Reward Models in Medical Reasoning](https://arxiv.org/abs/2604.17282) (04-2026)
- [Automating Expert-Level Medical Reasoning Evaluation of Large Language Models](https://arxiv.org/abs/2507.07988) (07-2025) — *MedThink-Bench*
- [Med-PRM: Medical Reasoning Models with Stepwise, Guideline-verified Process Rewards](https://arxiv.org/abs/2506.11474) (EMNLP, 06-2025)
- [Process-Supervised Reward Models for Verifying Clinical Note Generation: A Scalable Approach Guided by Domain Expertise](https://aclanthology.org/2025.emnlp-main.967) (EMNLP, 12-2024)

### Reference Reasoning
- [MedOmni-45°: A Safety–Performance Benchmark for Reasoning-Oriented LLMs in Medicine](https://arxiv.org/abs/2508.16213) (AAAI, 08-2025)
- [MedCaseReasoning: Evaluating and Learning Diagnostic Reasoning from Clinical Case Reports](https://arxiv.org/abs/2505.11733) (05-2025)
- [Quantifying the Reasoning Abilities of LLMs on Real-world Clinical Cases](https://www.nature.com/articles/s41467-025-64769-1) (Nature Communications, 03-2025) — *MedR-Bench*

## Trace Evaluators

### Trace-anchored Evaluators
*Judge the steps that are present.*

#### No External Anchor
The judgement rests on information internal to a model. *Blind spot: shares the generator's priors; depends on calibration.*

- **Parametric knowledge**
  - [MedHalu (MEDHALUDETECT): Hallucinations in Responses to Healthcare Queries by Large Language Models](https://arxiv.org/abs/2409.19492) (ICWSM, 09-2024)
- **Uncertainty-based**
  - [EvalQReason: A Framework for Step-Level Reasoning Evaluation in Large Language Models](https://arxiv.org/abs/2602.02295) (02-2026)
  - [Beyond Uncertainty Reduction: Calibrated Planning for Interactive Diagnosis](https://arxiv.org/abs/2608.27847) (10-2026)

#### External Knowledge
Statements are verified against a knowledge graph or an evidence corpus. *Blind spot: source coverage; invalid inferences between true statements.*

- **Knowledge graph**
  - [GraphCheck: Breaking Long-Term Text Barriers with Extracted Knowledge Graph-Powered Fact-Checking](https://aclanthology.org/2025.acl-long.729) (ACL, 02-2025)
- **Evidence corpus**
  - [Assessing Automated Fact-Checking for Medical LLM Responses with Knowledge Graphs](https://arxiv.org/abs/2511.12817) (AAAI, 11-2025) — *FAITH*
  - [FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation](https://arxiv.org/abs/2305.14251) (EMNLP, 05-2023)
  - [Evidence-based Fact-Checking of Health-related Claims](https://aclanthology.org/2021.findings-emnlp.297) (Findings of EMNLP, 11-2021) — *HEALTHVER*

#### Step Labels
Process reward models inherit the provenance of their labels. *Blind spot: label provenance; scores only produced steps.*

- **Rollout**
  - [MedS³: Towards Medical Small Language Models with Self-Evolved Slow Thinking](https://arxiv.org/abs/2501.12051) (01-2025)
- **Retrieval-verified**
  - [Scaling Medical Reasoning Verification via Tool-Integrated Reinforcement Learning](https://arxiv.org/abs/2601.20221) (01-2026) — *Med-TIV*
  - [Med-PRM: Medical Reasoning Models with Stepwise, Guideline-verified Process Rewards](https://arxiv.org/abs/2506.11474) (EMNLP, 06-2025)
- **Expert-injected**
  - [MedPRMBench: A Fine-grained Benchmark for Process Reward Models in Medical Reasoning](https://arxiv.org/abs/2604.17282) (04-2026)
  - [Process-Supervised Reward Models for Verifying Clinical Note Generation: A Scalable Approach Guided by Domain Expertise](https://aclanthology.org/2025.emnlp-main.967) (EMNLP, 12-2024) — *PRM-Clinic*

#### Dependency Structure
Each step is checked for whether its premises were established earlier in the trace. *Blind spot: false premises; alternatives never raised.*

- **Premise graph**
  - [VeriCoT: Neuro-symbolic Chain-of-Thought Validation via Logical Consistency Checks](https://arxiv.org/abs/2511.04662) (ICLR, 11-2025)
  - [Faithful or Just Plausible? Evaluating the Faithfulness of Closed-Source LLMs in Medical Reasoning](https://proceedings.mlr.press/v297/afolabi26a.html) (PMLR, 2026)

### Expectation-anchored Evaluators
*Judge the trace against what it should contain, and can therefore register omissions.*

#### Reference Reasoning
The trace is compared with clinician-written reasoning or a gold derivation; omission is measured as recall of reference steps. *Blind spot: accepts only one reasoning path.*

- **Clinician-written chain**
  - [Automating Expert-Level Medical Reasoning Evaluation of Large Language Models](https://arxiv.org/abs/2507.07988) (07-2025) — *LLM-w-Ref*
  - [MedCaseReasoning: Evaluating and Learning Diagnostic Reasoning from Clinical Case Reports](https://arxiv.org/abs/2505.11733) (05-2025) — *reasoning-recall judge*
  - [Quantifying the Reasoning Abilities of LLMs on Real-world Clinical Cases](https://www.nature.com/articles/s41467-025-64769-1) (Nature Communications, 03-2025) — *Reasoning Evaluator*
- **Gold formula and values**
  - [From Scores to Steps: Diagnosing and Improving LLM Performance in Evidence-Based Medical Calculations](https://aclanthology.org/2025.emnlp-main.548) (EMNLP, 09-2025)

#### Specification-based
The trace is scored against an a-priori specification of acceptable reasoning. *Blind spot: commissions the specification did not anticipate.*

- **Expert rubric**
  - [RubricsTree: Scalable and Evolving Open-Ended Evaluation of Personal Health Agents across Health Memory and Medical Skills](https://arxiv.org/abs/2606.18203) (06-2026)
  - [Case-Specific Rubrics for Clinical AI Evaluation: Methodology, Validation, and LLM-Clinician Agreement Across 823 Encounters](https://arxiv.org/abs/2604.24710) (04-2026)
  - [Health-SCORE: Towards Scalable Rubrics for Improving Health-LLMs](https://arxiv.org/abs/2601.18706) (01-2026)
  - [Rubrics as Rewards: Reinforcement Learning Beyond Verifiable Domains](https://arxiv.org/abs/2507.17746) (07-2025)
  - [MedHELM: Holistic Evaluation of Large Language Models for Medical Tasks](https://arxiv.org/abs/2505.23802) (05-2025)
  - [HealthBench: Evaluating Large Language Models Towards Improved Human Health](https://arxiv.org/abs/2505.08775) (05-2025)
  - [A Scalable Framework for Evaluating Health Language Models](https://arxiv.org/abs/2503.23339) (03-2025) — *Adaptive Precise Boolean*
- **Guideline derivation**
  - [GLEAN: Guideline-Grounded Evidence Accumulation for High-Stakes Agent Verification](https://arxiv.org/abs/2603.02798) (ICLR, 03-2026)
- **Source-document checklist**
  - [MEDIC: Towards a Comprehensive Framework for Evaluating LLMs in Clinical Applications](https://arxiv.org/abs/2409.07314) (09-2024)

## Evaluator Quality
Studies reporting how well evaluators agree with clinicians or detect labelled errors (see also the resources above).
- [When Rubrics Fail: Hallucinations Reveal Blind Spots in Medical AI Evaluation](https://arxiv.org/abs/2609.12718) (09-2026)
- [Case-Specific Rubrics for Clinical AI Evaluation: Methodology, Validation, and LLM-Clinician Agreement Across 823 Encounters](https://arxiv.org/abs/2604.24710) (04-2026)

## Cross-cutting Properties
Properties that are not separate criteria but map onto the five criteria.
- **Faithfulness**
  - [Measuring Faithfulness in Chain-of-Thought Reasoning](https://arxiv.org/abs/2307.13702) (07-2023)
  - [Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting](https://arxiv.org/abs/2305.04388) (NeurIPS, 05-2023)
- **Equity**
  - [A Toolbox for Surfacing Health Equity Harms and Biases in Large Language Models](https://arxiv.org/abs/2403.12025) (Nature Medicine, 03-2024) — *EquityMedQA*

## General-domain Foundations
General-domain techniques that medical trace evaluators adapt.
- [HuatuoGPT-o1, Towards Medical Complex Reasoning with LLMs](https://arxiv.org/abs/2412.18925) (12-2024)
- [Math-Shepherd: Verify and Reinforce LLMs Step-by-step without Human Annotations](https://arxiv.org/abs/2312.08935) (ACL, 12-2023)
- [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050) (ICLR, 05-2023)
- [ReCEval: Evaluating Reasoning Chains via Correctness and Informativeness](https://arxiv.org/abs/2304.10703) (EMNLP, 04-2023)
- [ROSCOE: A Suite of Metrics for Scoring Step-by-Step Reasoning](https://arxiv.org/abs/2212.07919) (ICLR, 12-2022)
- [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) (NeurIPS, 01-2022)
- [Training Verifiers to Solve Math Word Problems](https://arxiv.org/abs/2110.14168) (10-2021)

## Contributing
Contributions are very welcome! If you have / know of a paper on evaluating medical reasoning traces that is missing here, please **submit a pull request**. Please follow the existing format:

```
- [Paper Title](link) (Venue, MM-YYYY) [[code]](link)

Venue is the conference/journal; leave it out if the paper is not published yet (e.g., arXiv only).
MM-YYYY is the first public release (e.g., arXiv v1). Keep each list ordered from latest to oldest. Add the code link if available.

and which categories this paper falls into (see the taxonomy above).
```

We are especially interested in contributions that expand the evaluators, resources, meta-evaluations for high-stakes domains like medicine. Thank you.
