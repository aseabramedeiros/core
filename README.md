# CORE — Context-Oriented Reasoning and Explanation

A methodology for explainable AI over Context-Augmented Knowledge Graphs, integrating contextual evidence assessment with grounded neural language generation.

## Overview

Retrieving relevant information does not establish that the information is applicable to a particular context or that it justifies a conclusion. In recommendation, exploratory search, and decision-support systems, evidence may depend on temporal validity, provenance, situational conditions, and incomplete or conflicting knowledge.

CORE addresses this challenge by making contextual justification a structural part of the answer-generation process. It distinguishes three complementary properties:

| Property | Fundamental question |
|---|---|
| **Evidence traceability** | Which claims support a generated statement? |
| **Contextual applicability** | Under which conditions can those claims legitimately be used? |
| **Inferential support** | Do the available claims and interpretation rules justify the statement? |

Rather than constructing explanations after an LLM has produced an answer, CORE organizes and assesses the supporting evidence before neural generation, preserving the relationships required for contextualized explanations.

## Research Evolution

CORE extends **Structured Grounded Reasoning (SGRex)**, introduced in the paper [*Structured Grounded Reasoning: Explainable AI over Contextual Knowledge Graphs*](https://doi.org/10.1007/978-3-032-30809-2_32) at AIAI 2026.

SGRex established a structured retrieval, grounding, and generation pipeline using contextual knowledge graphs. CORE advances this foundation by explicitly formalizing contextual applicability, inference, incompleteness, conflicts, and explanatory dependencies.

| SGRex (AIAI 2026) | CORE |
|---|---|
| Structured contextual graph retrieval | Contextual evidence assessment |
| Evidence-linked generation | Context-conditioned explanation construction |
| Traceable support for generated statements | Explicit contextual and inferential justification |

The progression moves from identifying the evidence underlying an answer to establishing when and why that evidence justifies the answer.

## Methodology

![CORE methodology: query interpretation and contextual evidence grounding, contextual applicability, completeness and conflict analysis, evidence provenance and explanation construction, context-conditioned neural generation, and answer with explanation.](assets/methodology.svg)

*CORE: contextual reasoning and neural explanation generation.*

CORE operates over a **Context-Augmented Knowledge Graph (CoaKG)**, which combines graph claims, contextual mappings, and interpretation rules. Given a user query, the methodology produces a natural-language answer and a structured explanation that preserves the supporting evidence and its contextual and inferential dependencies.

### Six contextual operations

| Operation | Purpose |
|---|---|
| **Contextual Evidence Grounding** | Retrieves relevant contextualized claims and determines whether their explicit or derived contextual conditions are compatible with the query. |
| **Contextual Inference** | Derives implicit contextual relationships through interpretation rules, retaining the premises and rules supporting each derivation. |
| **Contextual Completeness Assessment** | Determines the proportion of required contextual dimensions for which established values are available, identifying unresolved information. |
| **Contextual Conflict Analysis** | Assesses semantic incompatibility and contextual overlap, distinguishing genuine conflicts from apparent disagreements caused by different scopes or missing qualifiers. |
| **Explanation Provenance Preservation** | Retains source, derivation, and assessment provenance to make the basis for explanatory statements inspectable. |
| **Context-Sensitive Explanation Construction** | Organizes supporting claims, contextual conditions, provenance, derivations, and evidential support status into a structured explanation. |

These operations inform **context-conditioned neural generation**. The LLM realizes the assessed evidence structure in natural language rather than independently establishing missing contextual conditions or replacing the interpretation rules.

### Epistemic distinctions

Contextual applicability distinguishes compatible, incompatible, and undetermined evidence. Evidential support distinguishes supported, contradicted, and undetermined statements. Missing context does not automatically establish incompatibility, and incomplete evidence does not establish factual contradiction.

Contextual completeness characterizes availability of the information required by a query, not its truthfulness. Conflict analysis requires both semantic incompatibility and contextual overlap; unresolved conflicts are preserved for qualified explanations rather than silently resolved.

## Scientific Contributions

- **Contextual evidence explanation:** an explicit distinction between evidence traceability, contextual applicability, and inferential support.
- **Integrated contextual reasoning methodology:** six complementary operations for evidence assessment and explanation construction, with explicit treatment of uncertainty and contextual conflicts.
- **Explainable neural generation:** a model-independent semantic interface preserving contextual assessments, source provenance, and inference dependencies in the evidence supplied to the LLM.
- **Empirical foundations:** evaluation of structured contextual grounding against text retrieval, graph retrieval, and prompt-only generation, complemented by illustrative analysis of the extended methodology.

## Architecture

CORE separates structured evidence assessment from neural realization through a semantic interface. Its architecture organizes the methodology into five functional stages:

1. **Query interpretation:** identification of relevant entities, relationships, and contextual requirements.
2. **Contextual evidence retrieval:** access to contextualized claims using the CoaKG.
3. **Evidence assessment:** evaluation of applicability, inference, completeness, and conflicts.
4. **Explanation construction:** organization of evidence, assessments, provenance, and derivations.
5. **Neural generation:** realization of the answer and explanation, conditioned on the assessed evidence.

The experimental grounding pipeline uses Python, SPARQL, structured knowledge graph retrieval, and LLM-based generation. The semantic interface does not require retraining the underlying language model.

## Application Domain: Recommendation Systems

Recommendation scenarios illustrate why contextual evidence matters. A promotional offer may be relevant to a user but no longer valid; a product may meet a price requirement but lack information about warranty coverage; two price records may disagree while referring to the same period.

For example, consider a smartphone recommendation requiring a price below $500 and an active warranty on a specified date.

| Evidence situation | Contextual explanation |
|---|---|
| Applicable offer and established active warranty | Supports the recommendation. |
| Offer valid only before the requested date | Establishes contextual incompatibility. |
| Missing warranty information | Leaves applicability undetermined rather than establishing incompatibility. |
| Conflicting applicable prices, both below $500 | Exact price remains unresolved, although both alternatives satisfy the price threshold. |

This illustrative example demonstrates how contextual assessment can support explanations that distinguish established conclusions, missing information, and unresolved conflicts.

## Experimental Evaluation

The empirical foundations of CORE were evaluated through the SGRex contextual grounding pipeline in a recommendation scenario. The expanded public dataset contains approximately **48,000 entities** and **182,000 relationships**, representing user behavior, product attributes, and semantic associations, with contextual qualifiers such as provenance, temporal validity, and confidence.

The experiments compared four configurations under common computational and generation conditions, using Gemini 2.0 Flash in Google Colab.

| Method | Accuracy (%) | Traceability (%) | Faithfulness (%) | Contextual validity (%) | Latency (ms) |
|---|---:|---:|---:|---:|---:|
| **Structured contextual grounding (SGRex)** | **91.4** | **98.7** | **96.9** | **97.5** | 842 |
| Graph Retrieval | 90.1 | 86.3 | 82.5 | 78.9 | 710 |
| Text-RAG | 88.7 | 74.8 | 69.4 | 71.2 | 655 |
| Prompt-only LLM | 83.5 | 42.6 | 37.9 | 45.3 | 590 |

Relative to Graph Retrieval, structured contextual grounding improved traceability by **12.4 percentage points**, faithfulness by **14.4 percentage points**, and contextual validity by **18.6 percentage points**, while maintaining an average response time below one second.

The larger gains in explanation quality than in accuracy highlight the value of making explicit contextual evidence available to neural generation. These quantitative results support CORE's empirical foundations; the six-operation methodology is examined through integrated illustrative analysis rather than through separate quantitative validation of each operation.

## Publication

### Foundational paper

**Structured Grounded Reasoning: Explainable AI over Contextual Knowledge Graphs**  
Antony Seabra, Claudio Cavalcante, and Sergio Lifschitz.  
IFIP International Conference on Artificial Intelligence Applications and Innovations (AIAI 2026), pp. 452–465.

[Publication — DOI: 10.1007/978-3-032-30809-2_32](https://doi.org/10.1007/978-3-032-30809-2_32)

## Citation

For the foundational work, please cite:

> Seabra, A., Cavalcante, C., & Lifschitz, S. (2026). Structured Grounded Reasoning: Explainable AI over Contextual Knowledge Graphs. AIAI 2026. https://doi.org/10.1007/978-3-032-30809-2_32
