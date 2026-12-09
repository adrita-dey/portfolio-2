# Content and image placement map

## Source of truth
Case-study text and media order were reconstructed from the original Google Sites Takeout **PUBLISHED** HTML pages in the supplied archive. Each project's `data/project-content.json` `blocks` array preserves the source page's sequence of headings, paragraphs, list items and images. The app renders those blocks inline in that order; images are not collected into a generic end-of-page gallery.

## Project mapping

| Portfolio project | Published source page | Image blocks |
|---|---|---:|
| A Secondhand Marketplace | `A Secondhand Marketplace.html` | 72 image references + 11 original Figma prototype links |
| ELMS Redesign | `ELMS Redesign_.html` | 23 |
| Designing with the Elements | `Designing with the Elements.html` | 32 |
| Transforming Crossroads | `Transforming Crossroads.html` | 33 |
| Rethinking Health Discussions on Reddit | `Rethinking Health Discussions on Reddit_.html` | 7 |
| Discord Without the Disconnect | `Discord Without the Disconnect _.html` | 7 |
| MoneyBridge | No detailed case-study page was present in the Takeout export | Dashboard link only; no invented case-study content |

## Placement behavior
- Every local image is resolved by its original Takeout filename to the corresponding local file under `assets/`.
- Images appear at their original position relative to the surrounding text and headings.
- When a short heading immediately follows an image in the source, it is retained as that image's caption.
- Repeated source references remain in the same sequence; the same source image can appear more than once if the original page references it more than once.
- The SecondHome Figma thumbnail references are retained as links to the original prototype rather than replaced with unrelated images.
- Homepage project cover illustrations are inline SVG artwork and remain separate from the case-study source images.

## Asset inventory
The package retains 178 original image files across the Home and project asset folders. All local image paths referenced by the case-study blocks were checked against the exported folder; no missing image references were found.

## Important source caveats
- The published Discord page contains a “Problems / Login page” section whose text refers to ELMS. It is preserved as published source content rather than silently rewritten; review it before presenting the portfolio publicly.
- The Designing with the Elements source metadata describes the role as an individual academic project while also listing a team size of 2. Both source statements are retained as source content; this package does not reconcile them.
- The SecondHome source timeline text is retained as published, including its unusual “November-October, 2026 · 6 weeks” wording.
