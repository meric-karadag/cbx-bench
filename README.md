<div align="center">

# CBX-Bench: A Human-Aligned MLLM Council for Benchmarking Concept Bottleneck Model Explanations

**Yusuf Meric Karadag &nbsp;·&nbsp; Gulay Oklan &nbsp;·&nbsp; Seref Baris Cagliyan &nbsp;·&nbsp; Umut Ozdemir &nbsp;·&nbsp; Emre Akbas**

[ECCV 2026 Workshop on Explainable Computer Vision (eXCV)](https://excv-workshop.github.io)

[Paper](https://arxiv.org/abs/2608.15404) &nbsp;|&nbsp; &nbsp;|&nbsp; [Leaderboard](#leaderboard)  &nbsp;|&nbsp; [Submitting to CBX-Bench](#submitting-to-cbx-bench) &nbsp;|&nbsp; [Citation](#citation)

</div>

<p align="center">
  <img src="figures/teaser.png" alt="CBX-Bench teaser figure" width="100%">
</p>

**CBX-Bench** is the first benchmark for quantitatively measuring the quality of Concept Bottleneck Model (CBM) explanations — without requiring concept ground truth or a shared concept vocabulary across methods. It is built on a human-preference study and validated with a council of open-weight multimodal large language model (MLLM) judges that recovers over **70%** of strict human preference rankings.

## Abstract

Concept Bottleneck Models (CBMs) are designed to make visual classification interpretable by expressing predictions through human-understandable concepts. Although interpretability is the central motivation for CBMs, they are still largely evaluated as predictive models by downstream classification accuracy, supplemented by isolated qualitative examples. This highlights a pressing need for quantitative measures, a challenge complicated by the infeasibility of ground-truth concept annotation at scale and the open nature of concept lists due to a lack of consensus. To fill this gap, we develop a multimodal large language model (MLLM) council that, given an image and its CBM explanation, produces an explanation quality score. To ground and validate the council, we first conduct a human study to establish a ground-truth reference for CBM explanation quality: for an image, annotators compare explanations from two of LF-CBM, VLG-CBM, and CBM-Suite and choose the more useful one, or mark them as equally good or equally bad, yielding 2,700 judgments over 900 image-comparison items on CUB-200, ImageNet-100, and Places365. Against this human reference, our five-model council, consisting of open-weight MLLMs, recovers over 70% of strict human preference rankings, rising to 83% on items where human annotators unanimously agree. Building on this validated council, we introduce **CBX-Bench**, a public benchmark and leaderboard: authors of new CBMs can submit their model's explanations, and CBX-Bench scores them with the council and maintains dataset-level rankings of explanation quality. CBX-Bench thus provides a human-aligned, scalable evaluation of CBM explanations beyond accuracy and isolated qualitative examples.

## Highlights

- **CBX-Bench**, the first benchmark for quantitative measurement of CBM explanation quality, without requiring concept ground truth or shared concept vocabularies.
- A **human preference study** covering three CBMs (LF-CBM, VLG-CBM, CBM-Suite), three datasets (CUB-200, ImageNet-100, Places365), 900 image-comparison items, and 2,700 human judgments.
- A **score-based MLLM judging protocol**: five open-weight judges (InternVL3.5-8B, Qwen3.5-4B, Qwen3.5-9B, Gemma4-E2B, Gemma4-E4B), scored on 1–9 scales and combined into a score-sum council, chosen for best recovery of human-derived CBM explanation rankings.
- Dataset-level rankings for five recent, prominent CBMs (LF-CBM, VLG-CBM, CBM-Suite, CaBM, and V2C-CBM), with the benchmark open to future submissions.

## Method

<p align="center">
  <img src="figures/methodology_diagram.png" alt="CBX-Bench methodology diagram" width="100%">
</p>

CBX-Bench is built in two stages:

1. **Human study.** For a fixed image, annotators compare two CBM explanations (top-5 contributing concepts for the predicted class) and choose the more useful one, or mark them as *equally good* or *equally bad*. Each item is annotated by three participants. This pairwise protocol is model-agnostic: two CBMs can be compared even if they use different concept vocabularies.
2. **MLLM council scoring.** Five open-weight MLLM judges independently score each CBM explanation on an integer scale (1–5, 1–7, or 1–9), given the image, the ground-truth class, the CBM's prediction, and its ranked concepts. The judges' scores are validated against the human preference labels, and the best-aligned aggregation (the **1–9 score-sum council**) is adopted as the official CBX-Bench scoring protocol.

For method $m$ and image $i$, let $s_{i,m,j} \in \{1, \dots, 9\}$ be the score assigned by judge $j \in \{1, \dots, 5\}$. The per-image, normalized CBX-Bench score is:

$$q_{i,m} = \frac{\sum_{j=1}^{5} s_{i,m,j} - 5}{40} \in [0, 1]$$

and the dataset-level CBX-Bench score for dataset $D$ is the mean over evaluated images:

$$Q_{D,m} = \frac{1}{|D|}\sum_{i \in D} q_{i,m}$$

Direct pairwise MLLM prompting (matching the human-study interface) was also tested, but was found to be sensitive to the order which candidate explanations are provided to MLLM. Swapping explanations' positions in the prompt changes the preferred-CBM label in 17.2%–33.2% of comparisons depending on the judge. For this reason, CBX-Bench uses **independent score-based judging**, not pairwise prompting, as its official scoring protocol. See [`prompts/`](prompts/) for full details and exact prompt templates for both protocols.

## Human study summary

| Dataset | Images | CBM pairs | Items | Human votes |
| --- | ---: | ---: | ---: | ---: |
| CUB-200 | 100 | 3 | 300 | 900 |
| ImageNet-100 | 100 | 3 | 300 | 900 |
| Places365 | 100 | 3 | 300 | 900 |
| **Total** | **300** | **3** | **900** | **2,700** |

Even with a pairwise interface, comparing CBM explanations is a difficult judgment task for humans:

| Consensus strength | Items | Percent |
| --- | ---: | ---: |
| No consensus | 109 | 12.1% |
| Majority consensus (2/3) | 508 | 56.4% |
| Unanimous consensus (3/3) | 283 | 31.4% |

Validated against this human reference, the 1–9 score-sum council recovers **70.7%** of strict human preference rankings (CBM-only, no ties) and **56.9%** of rankings including ties. Both alignment values are well above chance levels 50.0% and 34.9% respectively. Alignment rises to **83.3%** (CBM-only) and **75.6%** (with ties) on the subset of items where human annotators unanimously agree.

## Leaderboard

CBX-Bench scores are computed with the validated 1–9 score-sum MLLM council and normalized to $[0, 1]$. Scores below are computed on the fixed 100-image evaluation subset for each dataset. Test accuracy is classification accuracy on the corresponding full test set. **Bold** marks the top value per metric within each dataset.

(Last Updated: 14.08.2026)

### CUB-200

| Rank | Method | Venue | CBX-Bench score | Test acc. (%) |
| ---: | --- | --- | ---: | ---: |
| 1 | **CaBM** | ECCV'26 | **0.7088** | 76.92 |
| 2 | VLG-CBM | NeurIPS'24 | 0.5902 | 75.79 |
| 3 | CBM-Suite | CVPR'26 | 0.4905 | **86.73** |
| 4 | LF-CBM | ICLR'23 | 0.4855 | 74.31 |
| 5 | V2C-CBM | AAAI'25 | 0.3088 | 83.00 |

### ImageNet-100

| Rank | Method | Venue | CBX-Bench score | Test acc. (%) |
| ---: | --- | --- | ---: | ---: |
| 1 | **CaBM** | ECCV'26 | **0.7372** | 75.12 |
| 2 | VLG-CBM | NeurIPS'24 | 0.5528 | 73.15 |
| 3 | CBM-Suite | CVPR'26 | 0.5495 | 81.56 |
| 4 | LF-CBM | ICLR'23 | 0.5000 | 71.95 |
| 5 | V2C-CBM | AAAI'25 | 0.3706 | **84.10** |

### Places365

| Rank | Method | Venue | CBX-Bench score | Test acc. (%) |
| ---: | --- | --- | ---: | ---: |
| 1 | **CBM-Suite** | CVPR'26 | **0.6047** | **54.64** |
| 2 | LF-CBM | ICLR'23 | 0.5955 | 43.68 |
| 3 | VLG-CBM | NeurIPS'24 | 0.5817 | 41.92 |

(CaBM and V2C-CBM explanations are not available on this dataset.)
## Submitting to CBX-Bench

CBX-Bench is a living benchmark. Authors of new CBM methods can submit predictions and top-5 concept contributions; we score them with the validated MLLM council and add the method to the [leaderboard](#leaderboard).

Submit by **opening a GitHub issue**. One issue per method (or per method version). Unpublished and in-progress work is welcome: you do not need a published paper to get a CBX-Bench score.

### 1. Fill the official templates

Download the JSONL templates in [`submission_templates/`](submission_templates/):

| Dataset | Template | Lines |
| --- | --- | ---: |
| CUB-200 | [`cub_submission_template.jsonl`](submission_templates/cub_submission_template.jsonl) | 1000 |
| ImageNet-100 | [`imagenet100_submission_template.jsonl`](submission_templates/imagenet100_submission_template.jsonl) | 1000 |
| Places365 | [`places365_submission_template.jsonl`](submission_templates/places365_submission_template.jsonl) | 1000 |

You may submit any non-empty subset of the three datasets. Each submitted file must keep all 1000 lines. Do not add, drop, or reorder records, and do not change `dataset`, `img_path`, or `gt_class`.

Each line is one image:

```json
{
  "dataset": "cub",
  "img_path": "196.House_Wren/House_Wren_0139_187177.jpg",
  "gt_class": "House Wren",
  "pred_class": "House Wren",
  "top_concepts": ["pale brown upperparts", "a small, conical bill", "..."],
  "concept_weights": [0.92, 0.70, 0.64, 0.55, 0.51]
}
```

Fill only:

- `pred_class` — the class predicted by your CBM
- `top_concepts` — the top 5 concepts supporting that predicted class, ranked by concept contribution (concept activation × classifier weight for the predicted class)
- `concept_weights` — the corresponding contribution scores; same length as `top_concepts` (raw scores are fine; we normalize them for judging)

The first three lines of each template are filled as format examples. Replace them with your model's outputs like every other line.

Images follow the standard dataset layouts used by the original CBM papers (CUB-200-2011 test split, ImageNet-100 validation split, Places365-Standard validation). `img_path` is relative to that split root.

We evaluate a **hidden 100-image subset** of each 1000-image file (one image from each of 100 classes). Please run your CBM on every listed image.

### 2. Open an issue and share a Google Drive link

In the issue, include:

- Method name as it should appear on the leaderboard
- If the method is published, please share the paper title, venue/year, and a URL (arXiv or PDF). If it is not published, please say so.
- Optional code / model URL
- Optional full test-set accuracy for each submitted dataset (reported in the leaderboard next to the CBX-Bench score)
- Which datasets you are submitting
- Optional short (2–3 sentence) description of the method
- A **public Google Drive link** to a folder with at most the three filled JSONL files

Please put the `.jsonl` files in the Drive folder directly (do not zip them). Use the official template filenames, or `{method}_cub.jsonl`, `{method}_imagenet100.jsonl`, `{method}_places365.jsonl`.

The Drive folder must be shared as **anyone with the link can view**. Do not use “restricted” sharing and do not set an expiry date. We cannot process submissions that require an access request.

Please do not paste JSONL contents into the issue body, and please do not attach files to the issue.

### 3. What we do after you submit

1. We check the schema (1000 lines, unchanged paths/labels, `top_concepts` aligned with `concept_weights`).
2. We score the hidden evaluation images with the official 1–9 score-sum MLLM council.
3. We post dataset-level CBX-Bench scores on the issue and update this README leaderboard. Unpublished methods are listed with venue *unpublished* until you send a citation.

We aim to process complete submissions within about two weeks. Incomplete files, restricted Drive links, or modified templates will delay review; we will comment on the issue with what to fix.

Please submit a method only once unless you are releasing a new version. If you resubmit, say what changed.

## MLLM judge prompts

The exact prompt templates used for MLLM judging are provided in [`prompts/`](prompts/):

- [`score_based_judge_prompt.md`](prompts/score_based_judge_prompt.md) — the official CBX-Bench protocol: independent 1–5 / 1–7 / 1–9 scoring of a single CBM explanation.
- [`pairwise_judge_prompt.md`](prompts/pairwise_judge_prompt.md) — the pairwise-comparison prompt used only for the position-bias ablation, not for official scoring.

## Citation

If you use CBX-Bench, please cite:

```bibtex
@inproceedings{karadag2026cbxbench,
  title     = {{CBX-Bench}: A Human-Aligned {MLLM} Council for Benchmarking Concept Bottleneck Model Explanations},
  author    = {Karadag, Yusuf Meric and Oklan, Gulay and Cagliyan, Seref Baris and Ozdemir, Umut and Akbas, Emre},
  booktitle = {ECCV 2026 Workshop on Explainable Computer Vision (eXCV)},
  year      = {2026}
}
```

(See [`CITATION.bib`](CITATION.bib).)

## License

To be determined.
