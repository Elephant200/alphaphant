# Retrieval Evaluation

## Data

The photos show bull elephants in the Elephants Alive database, Greater Kruger Area, South Africa, from 2003 to 2022. Before method development, the dataset was filtered:

1. Keep only photos that show the ear contour without significant occlusion and without an extremely oblique viewpoint.
2. Keep at most ten sighting ear pairs for each elephant.
3. Remove the elephants with fewer than three sighting ear pairs.

After filtering, the dataset has 1,136 sightings of 212 elephants.

## Split

1. Shuffle the elephants with random seed 42.
2. Sort the elephants from most to fewest sightings. Elephants with equal counts keep their shuffled order.
3. Assign each elephant in turn to the set that has fewer sightings at that time.

After the split, repeated sightings of the same encounter were removed from both sets, and then the elephants with fewer than three sightings. The tuning set has 106 elephants and 564 sightings. The benchmark set has 103 elephants and 555 sightings. All Alphaphant settings were tuned on the tuning set. The benchmark set was evaluated only after all settings were fixed. All sightings of an elephant are in the same set.

The ear-segmentation and landmark models train and validate on elephants that are in neither set. The landmark model's test split uses tuning-set ears. No benchmark elephant is in any model split.

## Protocol

The evaluation is leave-one-sighting-out. For each sighting in the set:

1. Use the sighting as the query.
2. Match the query against all other sightings in the set, grouped by elephant.
3. Find the rank of the correct elephant: one plus the number of elephants with a strictly higher candidate score.

The metrics are top-k accuracy for k = 1, 5, 10, and 15, and mean reciprocal rank. Each metric has two averages:

- **Query-weighted (micro):** each query has equal weight.
- **Identity-weighted (macro, prefix `macro_`):** average over the queries of each elephant, then over the elephants.

The 95% confidence intervals are percentile bootstrap intervals with 100,000 resamples. Each resample draws elephants with replacement and keeps all queries of each drawn elephant.

The CurvRank baseline implements the descriptor and ranking stages of the CurvRank v2 Wildbook plugin, with its elephant configuration. It uses the ear contours from Alphaphant's ear preparation.

## Command

```bash
uv run eval [path] [--matcher {alphaphant,curvrank}] [--workers N]
```

`path` is a CSV file with the columns `known_elephant_name,sighting_id,left_photo_id,right_photo_id`. Each row is one sighting ear pair. The default is the private benchmark set.
