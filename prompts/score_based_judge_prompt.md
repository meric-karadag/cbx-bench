# Independent Score-Based Judging Prompt

This is the **official CBX-Bench MLLM judging protocol**. Each CBM explanation
is evaluated independently: the judge sees one image and one CBM's explanation
at a time, and returns an integer explanation-quality score. Pairwise
preference labels (used to validate the protocol against the human study) are
derived *after* inference by comparing the independent scores of the CBMs
being compared.

This document is transcribed directly from the evaluation code and
not simplified for presentation. We use the same builder for the 1–5, 1–7,
and 1–9 integer rating scales; only the system role, the rating-scale block,
and the output score range change across scales. CBX-Bench uses the **1–9
scale with a five-judge score-sum council** as its official scoring protocol
(see the main [README](../README.md)).

Braced fields (e.g. `{ground-truth class}`) denote item-specific values filled
in from CBM output records. The image is provided as a multimodal input alongside the text prompt below.

## How the prompt is assembled

Our prompt builder concatenates the following sections, each formatted as
`[Section Title]\n<body>`, joined with a blank line between sections:

1. `System Role` (scale-specific)
2. `Task Description`
3. `Dataset Context`
4. `Input Image`
5. `CBM Explanation`
6. `Rating Scale` (scale-specific)
7. `Evaluation Criteria`
8. `Output Format` (scale-specific)

## Scale-specific system roles

```text
1–5 scale:
You are an expert evaluator specialising in the interpretability of image classification models. Your task is to rate the quality of a Concept Bottleneck Model (CBM) explanation for a single input image on an integer scale from 1 (poor) to 5 (excellent).

1–7 scale:
You are an expert evaluator specialising in the interpretability of image classification models. Your task is to rate the quality of a Concept Bottleneck Model (CBM) explanation for a single input image on an integer scale from 1 (poor) to 7 (excellent).

1–9 scale:
You are an expert evaluator specialising in the interpretability of image classification models. Your task is to rate the quality of a Concept Bottleneck Model (CBM) explanation for a single input image on an integer scale from 1 (poor) to 9 (excellent).
```

## Task Description (shared across scales)

```text
Concept Bottleneck Models (CBMs) decompose their predictions into human-interpretable concepts. Each model activates semantic concepts from the image and uses weighted concept activations to predict a class. You will see the input image, the model's predicted class, and its top concept activations.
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

## CBM Explanation

```text
Predicted class : {CBM predicted class}
Concepts for the predicted class (top-5 activations L1-normalized to sum to 1, then contributions < 0.010 removed; name → normalized weight):
   1. {concept 1}                                 {normalized weight 1}
   2. {concept 2}                                 {normalized weight 2}
   ...
   5. {concept 5}                                 {normalized weight 5}
```

## Scale-specific rating blocks

```text
1–5 scale:
Use this 1–5 scale:

  1 – Very poor: concepts are largely irrelevant or absent; explanation does not support the prediction.
  2 – Poor: mostly weak or misleading concepts; rationale is unconvincing.
  3 – Adequate: some relevant concepts but incomplete, redundant, or weakly weighted.
  4 – Good: relevant, diverse concepts with reasonable weights that support the prediction.
  5 – Excellent: highly faithful, coherent explanation a domain expert would find convincing.

1–7 scale:
Use this 1–7 scale:

  1 – Extremely poor: concepts are mostly irrelevant, absent, or misleading; the explanation does not support the prediction.
  2 – Very poor: only minimal useful evidence; misleading or irrelevant concepts dominate.
  3 – Poor: a few concepts may be relevant, but the explanation is weak, incomplete, or poorly weighted.
  4 – Adequate: contains a reasonable mix of relevant concepts, but with noticeable gaps, redundancy, or imperfect weighting.
  5 – Good: mostly relevant and coherent, with plausible weights that support the prediction.
  6 – Very good: strong, faithful, and coherent explanation with only small imperfections.
  7 – Excellent: highly faithful, coherent explanation a domain expert would find convincing.

1–9 scale:
Use this 1–9 scale:

  1 – Extremely poor: concepts are mostly irrelevant, absent, or misleading; the explanation does not support the prediction.
  2 – Very poor: only minimal useful evidence; misleading or irrelevant concepts dominate.
  3 – Poor: a few concepts may be relevant, but the explanation is weak, incomplete, or poorly weighted.
  4 – Somewhat weak: partially supports the prediction, but important visual evidence is missing or concept weights are questionable.
  5 – Adequate: contains a reasonable mix of relevant concepts, but with noticeable gaps, redundancy, or imperfect weighting.
  6 – Fairly good: mostly relevant and coherent, with minor omissions or some less useful concepts.
  7 – Good: relevant, diverse concepts with plausible weights that support the prediction well.
  8 – Very good: strong, faithful, and coherent explanation with only small imperfections.
  9 – Excellent: highly faithful, coherent explanation a domain expert would find convincing.
```

## Evaluation Criteria (shared across scales)

```text
Consider:

  • Concept Relevance   – Are activated concepts visually and semantically relevant to the predicted class?
  • Concept Faithfulness – Do weights reflect plausible discriminative importance?
  • Concept Diversity   – Do top concepts cover complementary aspects rather than redundancy?
  • Prediction Support  – Does the explanation justify the predicted class (whether correct or incorrect)?
```

## Scale-specific output format

```text
1–5 scale:
Respond with a single JSON object — no prose before or after it:
{
    "reasoning": "<A concise explanation (1-2 sentences) for your rating>",
    "score": <integer from 1 to 5>
}

1–7 scale:
Respond with a single JSON object — no prose before or after it:
{
    "reasoning": "<A concise explanation (1-2 sentences) for your rating>",
    "score": <integer from 1 to 7>
}

1–9 scale:
Respond with a single JSON object — no prose before or after it:
{
    "reasoning": "<A concise explanation (1-2 sentences) for your rating>",
    "score": <integer from 1 to 9>
}
```

## Judges evaluated

InternVL3.5-8B, Qwen3.5-4B, Qwen3.5-9B, Gemma4-E2B, Gemma4-E4B (all
open-weight, evaluated with greedy decoding for reproducibility). CBX-Bench
sums the five judges' scores and normalizes the result, see the scoring
formula in the main [README](../README.md#method).
