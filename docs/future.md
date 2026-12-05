# Future Research

- **Input quality:** flag oblique, wrinkled, or occluded photos. Leave occluded or folded parts of the ear contour out of the comparison. Fine-tune ear segmentation on hand-annotated contours, or try other segmentation and landmark models.
- **Identity signals:** combine Alphaphant with an embedding model trained on elephants, or add vein, scar, hole, tusk, or body evidence, for ears with few tears.
- **Open set retrival:** detect queries of elephants that are not in the catalog.
- **Harder tests:** Measure accuracy on larger catalogs. Match queries with only one ear, not both.
- **Application:** select the ear pair from all photos of a sighting automatically, then run the same pipeline. Sort unmatched archive photos by the score gap between the first and second candidates, and review the largest gaps first.
