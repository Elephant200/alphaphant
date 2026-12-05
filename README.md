# Alphaphant: Automated Re-Identification of African Savanna Elephants Using Ear Tears

![African Elephant](https://africageographic.com/wp-content/uploads/2020/01/Guest-Dr.jpg)

Reliable identification of individual elephants is fundamental for elephant conservation. However, manual re-identification requires substantial time and experience because elephants lack distinctive markings such as stripes or spots. We present Alphaphant, an automated system for elephant re-identification that ranks elephant candidates using tear patterns along the ear margin.

## How It Works

![Overview of the Alphaphant pipeline](docs/images/pipeline_overview.png)

**Overview of the Alphaphant pipeline.** A schematic of the Alphaphant pipeline, from ear preparation using AI models (a-c) to alpha shapes (d) and tear profiles (e) to matching (f), aggregation, and ranking (g).

Alphaphant uses AI models to find the contour of the ear and compares this contour with alpha shapes, which approximate the ear without tears, to construct a tear profile that shows the location and size of each tear. It then computes a similarity score with a weighted Jaccard similarity between tear profiles, which are first aligned to account for variations such as differences in viewpoint. Finally, it aggregates ear similarities with a smooth maximum to produce one score per elephant.

## Results

We evaluate Alphaphant on a held-out benchmark of 568 high-quality sightings of 106 bulls from the Elephants Alive database, achieving 84.5% top-1 and 95.1% top-10 accuracy, compared to 76.9% and 91.9% for our CurvRank implementation, respectively, where both methods use the same contours (top-1 difference 7.6 percentage points, 95% CI 3.5-11.9). Alphaphant does not require training on individual elephants, so new elephants can be added to the catalog without retraining. Because tear profiles intuitively look like a flattened, one-dimensional version of the ear contour, researchers can see which tears match and thus contribute to the similarity score.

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
