# Alphaphant: Automated Identification of African Savanna Elephants From Ear Tear Patterns

![African Elephant](https://africageographic.com/wp-content/uploads/2020/01/Guest-Dr.jpg)

Reliable identification of individual elephants is fundamental for elephant conservation. However, manual identification requires substantial time and experience because elephants lack distinctive markings such as stripes or spots. We present Alphaphant, an automated system for elephant identification that ranks elephant candidates using tear patterns along the ear margin.

## How It Works

![Overview of the Alphaphant pipeline](docs/images/pipeline_overview.png)

**Overview of the Alphaphant pipeline.** A schematic of the Alphaphant pipeline, from ear preparation using AI models (a-c) to alpha shapes (d) and tear profiles (e) to matching (f), aggregation, and ranking (g).

Alphaphant uses AI models to find the contour of the ear: [SAM 3](https://arxiv.org/abs/2511.16719) segments the ear, and a [fine-tuned YOLO26n-pose model](https://huggingface.co/Elephant200/alphaphant-anchor-model-weights) finds the two points where the ear attaches to the head. Alphaphant compares this contour with alpha shapes, which approximate the ear without tears, to construct a tear profile that shows the location and size of each tear. It then computes a similarity score with a weighted Jaccard similarity between tear profiles, which are first aligned to account for variations such as differences in viewpoint. Finally, it aggregates ear similarities with a smooth maximum to produce one score per elephant.

## Results

We evaluate Alphaphant on a held-out benchmark of 555 high-quality sightings of 103 bulls from the Elephants Alive database, achieving 84.7% top-1 and 95.0% top-10 accuracy, compared to 76.6% and 91.5% for our CurvRank implementation, respectively, where both methods use the same contours (top-1 difference 8.1 percentage points, 95% CI 4.1-12.4). Alphaphant does not require training on individual elephants, so new elephants can be added to the catalog without retraining. Because tear profiles intuitively look like a flattened, one-dimensional version of the ear contour, researchers can see which tears match and thus contribute to the similarity score.

## Development

Run Python from the repo root with `uv`:

```bash
uv run pytest
uv run ruff check .
uv sync --all-groups
```

See [AGENTS.md](AGENTS.md) for agent and contributor guidelines.

## Evaluation

Run the standard retrieval evaluation with `uv run eval`. Pass a manifest path to evaluate a different benchmark manifest.

## Documentation

- [Pipeline](docs/pipeline.md)
- [Evaluation](docs/evaluation.md)
- [Glossary](docs/context.md)
- [Future research](docs/future.md)
- [Current status](docs/status.md)
