# Alphaphant Context

Use these terms in the docs, the docstrings, and the code. Replace the terms after _Avoid_. [pipeline.md](pipeline.md) defines the other algorithm terms where it uses them.

**Sighting**: The photos of one elephant at one observed event.
_Avoid_: Encounter

**Photo**: One immutable original photo of a sighting, with a permanent UUIDv4 photo ID.
_Avoid_: Image, for the domain object

**Sighting ear pair**: One high-quality photo of the left ear and one of the right ear, from the same sighting. One photo can supply both ears.

**Query**: The sighting ear pair that Alphaphant matches against the catalog.

**Known elephant**: An individual elephant in the catalog.

**Catalog**: The reference sighting ear pairs of the known elephants, grouped by known elephant.
_Avoid_: Gallery

**Reference sighting**, **reference ear**: A sighting ear pair in the catalog, and one ear of it.

**Landmark**: The upper or lower end of the outer edge of an ear, from the landmark model.
_Avoid_: Endpoint, keypoint

**Contour anchor**: A landmark moved to the nearest point of the mask boundary.

**Ear contour**: The ear boundary from the upper contour anchor to the lower contour anchor.
_Avoid_: Ear margin, for the computed path

**Declared side**, **inferred side**: The side that the sighting ear pair gives to a photo, and the side that ear preparation calculates for an ear.

**Alpha shape**: Approximately, the region that a disc of radius `α R` cannot enter from outside the ear contour.
_Avoid_: Alpha hull

**Tear profile**: The depths of one ear at one alpha scale, at angles from 0° to 180°.
_Avoid_: Tear signature, embedding

**Alignment**: One stretch and one shift of all channels of the query ear.
_Avoid_: Transform

**Ear similarity**: The highest alignment score of a query ear against one reference ear of the same side.
_Avoid_: Similarity score

**Left score**, **right score**, **candidate score**: The log-mean-exp of one known elephant's ear similarities on one side, and the mean of the two side scores.
_Avoid_: Probability, confidence

**Identity decision**: A reviewer's decision about which elephant a sighting shows. Alphaphant ranks the candidates. The reviewer makes the decision.

**Tuning set**, **benchmark set**: The 106 elephants used to tune the settings, and the 103 held-out elephants used for the final evaluation.
_Avoid_: Validation set, training set, test set
