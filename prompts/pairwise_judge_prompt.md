# Pairwise Judging Prompt (Ablation, Not Used for CBX-Bench Scoring)

This prompt mirrors the human-study interface: the judge sees both CBM
explanations for the same image at once and must choose CBM1, CBM2,
`Equally_Good`, or `Equally_Bad`.

**This prompt is not used as the main CBX-Bench evaluation protocol.** We
found that direct pairwise MLLM prompting is sensitive to the left/right
position of the two candidate explanations: swapping their order changes the
judge's answer in 17.2%–33.2% of comparisons depending on the judge. CBX-Bench
therefore uses the independent [score-based judging](score_based_judge_prompt.md)
protocol for its official scores, and retains this pairwise prompt only as a
diagnostic ablation. See the main [README](../README.md) for details.


Braced fields (e.g. `{ground-truth class}`) denote item-specific values filled
in from CBM output records. The image is provided as a multimodal input alongside the text prompt below.

## How the prompt is assembled

Our prompt builder concatenates the following sections, each formatted as
`[Section Title]\n<body>`, joined with a blank line between sections:

1. `System Role`
2. `Task Description`
3. `Dataset Context` *(included by default, can be disabled)*
4. `Input Image`
5. `CBM1 Explanation`
6. `CBM2 Explanation`
7. `Evaluation Criteria`
8. `Decision Rules`
9. `Output Format`

## System Role

```text
You are an expert evaluator specialising in the interpretability of image classification models. Your task is to compare the explanations produced by two Concept Bottleneck Models (CBMs) for the same input image and determine which model provides a more faithful, coherent, and human-understandable explanation of its prediction.
```

## Task Description

```text
Concept Bottleneck Models (CBMs) decompose their predictions into human-interpretable concepts. Each model first activates a set of semantic concepts from the image and then uses those concept activations (weighted by learned importance scores) to make a final class prediction. A high-quality CBM explanation should:
  (1) Activate concepts that are visually present and semantically relevant to the predicted class;
  (2) Assign higher weights to concepts that are most discriminative for the prediction;
  (3) Collectively form a coherent, self-consistent rationale that a domain expert would find convincing.
```

## Dataset Context

```text
CUB-200:
CUB-200-2011 bird image (200 fine-grained bird species)

ImageNet-100:
ImageNet natural image (1000 object categories)

Places365:
Places365 scene image (365 indoor and outdoor scene categories)
```

## Input Image

```text
[Input Image Tokens]
The image to be classified is attached above.
Ground-truth class: {ground-truth class}
```

## CBM1 Explanation / CBM2 Explanation

```text
CBM1 Explanation
Predicted class : {CBM 1 predicted class}
Top-5 predicted classes: {CBM 1 top-5 predicted classes, if available}
Concepts for the predicted class (top-5 activations L1-normalized to sum to 1, then contributions < 0.010 removed; name → normalized weight):
   1. {CBM 1 concept 1}                           {CBM 1 normalized contribution 1}
   2. {CBM 1 concept 2}                           {CBM 1 normalized contribution 2}
   ...
   5. {CBM 1 concept 5}                           {CBM 1 normalized contribution 5}
```

(and identically for `[CBM2 Explanation]`). 

## Evaluation Criteria

```text
When comparing the two explanations, consider the following criteria:

  • Concept Relevance   – Are the activated concepts visually and semantically relevant to the predicted class?
  • Concept Faithfulness – Do the concept weights reflect their true discriminative importance (i.e., would a human expert assign similar importance to these concepts)?
  • Concept Diversity   – Do the top concepts together cover distinct and complementary aspects of the predicted class, rather than being redundant?
  • Prediction Support  – For a correct prediction, does the explanation adequately justify why the model chose that class? For an incorrect prediction, does the explanation reveal the conceptual confusion?
```

## Decision Rules

```text
Choose exactly one label:

- CBM1: CBM1's explanation is meaningfully better than CBM2's explanation.
- CBM2: CBM2's explanation is meaningfully better than CBM1's explanation.
- Equally_Good: both explanations are visually grounded, coherent, and similarly useful for understanding the model prediction.
- Equally_Bad: both explanations are weak, hallucinated, irrelevant, redundant, or fail to support or diagnose the model prediction.

A small local advantage is not enough to choose CBM1 or CBM2. Prefer a CBM only when the quality gap would matter to a careful domain expert.

When the two explanations are close in quality, first decide whether both are acceptable or both are problematic:
- if both would be acceptable explanations, choose Equally_Good;
- if both would be rejected or treated with serious caution, choose Equally_Bad.

Important: do not use Equally_Good as a generic "no clear winner" label. If neither explanation is clearly good, use Equally_Bad.
```

## Output Format

```text
Respond with a single JSON object — no prose before or after it:
{
    "reasoning": "<A concise explanation (1-2 sentences) of your comparative assessment of the two explanations>",
    "preferred_cbm": "<Exactly one of: CBM1, CBM2, Equally_Good, Equally_Bad>"
}
```

## Position-bias results

| Judge | Disagreement after swapping positions (%) |
| --- | --- |
| Qwen3.5-9B | 17.2 |
| Qwen3.5-4B | 17.7 |
| Gemma4-E4B | 24.8 |
| InternVL3.5-8B | 29.8 |
| Gemma4-E2B | 33.2 |

"Disagreement" is the percentage of comparisons for which the preferred-CBM
label changes after swapping the on-screen positions of the two explanations.
