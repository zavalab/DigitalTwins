# Digital Twins

Website of the digital twins published by the Zavala Lab (University of Wisconsin–Madison): <https://zavalab.github.io/DigitalTwins/>

This repository holds the published pages. The code and the user guides of the twins live in their own repositories.

| Twin | Use | Published at | Code and guide |
|---|---|---|---|
| Distillation Column | Research | <https://zavalab.github.io/DigitalTwins/distillation-column/> | <https://github.com/zavalab/DigitalTwinsPaper> |
| Tennessee Eastman Process | Research | <https://zavalab.github.io/DigitalTwins/tennessee-eastman/> | <https://github.com/zavalab/DigitalTwinsPaper> |
| ChemE Digital Twins (collection of 14 twins) | Education, Outreach | <https://zavalab.github.io/DigitalTwins/ChemE-Digital-Twins/> | |

## Adding or updating a twin

1. Copy the built twin into its own folder here, with the page named `index.html`.
2. Add a preview image to `assets/` (1200 px wide).
3. In `index.html`, copy one `<article>` block, set `data-kind` to its uses (`research`, `education`, `outreach`; several allowed), and change the label, picture, text and links.

The pages of the distillation and Tennessee Eastman twins are copies of the files in `zavalab/DigitalTwinsPaper`; when a twin changes there, copy the new file here.
