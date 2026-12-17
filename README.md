# situationshipin.space

Public GitHub Pages canary for reviewing a bounded, paginated selection of
[Izzi](https://github.com/bdekoz/izzi) visual artifacts and human-selected
aesthetic references.

The site is static. Draft feedback stays in browser `localStorage` until the
reviewer downloads JSON or explicitly opens a public GitHub issue draft. The
site contains no account token, analytics, autoplay, source audio, or source
MKV episodes. Selected large MKVs remain inspectable through derived ten-frame
filmstrips and independently reviewable numbered thumbnails.

Aesthetic-reference collections use compact public derivatives rather than
source originals. Reviewers can classify each reference as positive, negative,
held, or excluded evidence, then return a hash-bound JSON review package or
prepare a public issue with a suggested Codex handoff prompt.

## Local preview

Serve the repository root over HTTP so the browser can fetch the JSON catalog:

```sh
python3 -m http.server 8080
```

Then open `http://127.0.0.1:8080/`.

Validate the bounded public payload locally:

```sh
node --test scripts/*.test.mjs
node scripts/check-review-site.mjs
```

The browser-catalog tests run the real catalog through the same validator used
by Plans, Proofs and Style. They cover audio without image dimensions, direct
video/audio previews, visual dimensions, duplicate identities and archived
plans. Keep this check in the deployment workflow: the static payload audit
alone does not establish that the browser can render a new media type.

Use the homepage to choose a review surface. Featured workflow diagrams and
the published Here Lies Trouble video are on Proofs. Plans leads with the
two project plans, Here Lies Trouble and Duotone 111. Supporting documents
appear below the projects. The Project filter groups records by `project`
and falls back to `family`. Use `archived: true` to move an inactive project’s
records into the archive without changing their production status.
The archive also includes stale and superseded editions.
The navigation on each main surface returns to Home or another view.
Project proposals prepare an issue for human triage; there is no automatic
issue-to-production workflow in this repository.

After intentionally changing the catalog or portal code, refresh the measured
build receipt and rerun the checker:

```sh
node scripts/update-build-manifest.mjs
node scripts/check-review-site.mjs
```

## Workflow diagrams and local models

[Open the diagram index](https://situationshipin.space/review/workflow-v2-diagram-index/)
for three views: Compute software, compute resources and the
Workflow diagram. Each has PNG, zoomable SVG and editable Mermaid downloads.
The November 17 refresh for issue #82 adds the completed HLT CPU replay path,
MOSS appearance and SAM extraction roles, and separates recorded fal canaries
from the proposed provider/model migration. The diagram index links the complete
local film and current Stage 5 records.
The October 27 inventory places
both DeepSeek V4 Flash (`ds4` / ROCm, on demand) and `ornith-1.5:35b`
(Ollama) on eureka, sharing its 96 GiB GPU allocation.

Edit the three tagged Mermaid blocks in Izzi's `docs/workflows.md`. Their
hardware/model evidence is
`resources.static/workflows/local-model-inventory.20261027.json`; the
accepted August hardware/software map remains a historical snapshot in
`docs/development/sessions/20260817.fal.ai_stage_2.md`, section 5.2.1.

Render using Mermaid 11.16.1 / CLI 11.16.0 with the installed Chrome browser:
the three layouts revised for issues #78–#80 use explicit SVG coordinates
and librsvg/Pycairo PNG export. This preserves equal workflow boxes,
rectangular hosts arranged in a triangle, and the Compute software groups
for Custom Software, Local Database, Local AI and Hosted AI. The per-diagram configurations
record the layout; the Mermaid blocks supply labels and connections.

```sh
workflow_tools=$(mktemp -d)
PUPPETEER_SKIP_DOWNLOAD=1 npm install --prefix "$workflow_tools" \
  @mermaid-js/mermaid-cli@11.16.0 mermaid@11.16.1 puppeteer@24.16.0
python3 /home/bkoz/src/izzi/scripts/render-workflow-diagrams.py \
  --mmdc "$workflow_tools/node_modules/.bin/mmdc" --update-doc-images
```

After committing the source, prepare this site's bounded publication:

```sh
node scripts/publish-workflow-diagrams.mjs \
  --izzi-commit <40-hex-source-commit> \
  --izzi-root /home/bkoz/src/izzi \
  --diagrams-dir /home/bkoz/src/izzi/outputs/workflows-v2/20261117-review-82
node scripts/update-build-manifest.mjs
node scripts/check-review-site.mjs
```

The publisher verifies every render-packet file against its receipt before
copying it. Downloads live under `review/media/workflow-v2-diagrams/`;
Mermaid sources use `.mermaid.txt` URLs and download as `.mmd` files. The
index also links the inventory, render receipt, render configuration and
commit-pinned editable documentation. Updated diagrams await human review.

## Complete local Here Lies Trouble review

[Watch the complete 52:35 local film](https://situationshipin.space/review/here-lies-trouble-local-full-20261117/).
This is a 720 × 1280/24 fps review derivative of the November 1 episode-v1
delivery. It preserves all 75,729 frames and copies the source AAC audio.
English WebVTT captions and the current Stage 5 session/durable workflow are
published with it. Full-film human review remains open.

The video is hosted as a versioned GitHub release asset because it exceeds the
16 MiB per-file Pages budget. The catalog retains its exact URL, release/asset
identity, byte count and SHA-256. A local, hash-checked receipt records GitHub's
upload digest and the canonical source hash. `review-media.mjs` validates this
contract; CI checks the receipt offline, and publication verifies live playback.
The build manifest reports external bytes separately from the bounded Pages
payload. This review derivative is not a backup of the lossless production tree.

Reproduce publication after preparing and verifying the release upload:

```sh
node scripts/publish-hlt-local-full.mjs --approve PROJECT-APPROVED \
  --izzi-root /home/bkoz/src/izzi --izzi-commit <40-hex-source-commit> \
  --packet /home/bkoz/src/izzi/outputs/review-publication/here-lies-trouble-local-full-20261117
node scripts/update-build-manifest.mjs
node --test scripts/*.test.mjs
node scripts/check-review-site.mjs
```

The publisher reads committed Stage 5 Markdown, retains original downloads,
and creates readable versions with pinned repository links and explicit local
archive references. The previous 103-second provider review remains available
as historical comparison.

## Here Lies Trouble — current Stage 4 review

[Open the review package](https://situationshipin.space/review/here-lies-trouble-stage-4/).
It includes the complete **103-second** Stage 4 allocation, the canonical
`here-lies-trouble.20261026.fourth-draft.txt` and fresh PDF, Fountain and FDX
exports, plus the October 26 format-fit, production-breakdown and
production-details documents. All 191 screenplay turns are retained.
The three Markdown downloads preserve their source bytes; readable web
versions resolve published links and label unavailable working files as
local archive references.

This published sequence covers turns 1–9 and retains the October 26 provider
review status: terrain accepted, reciprocal gaze and speaking mouths unfinished.
The later local production delivered a complete 52:35.375 film on November 1;
its full-length human review remains open. See the
[current local-production guide](https://bdekoz.github.io/izzi.public/docs/visual_workflow/tool_moss_local.html).
This site hosts the earlier 1:43 video and the complete audio listening proxy,
not the later full-length local movie. Publication does not imply creative acceptance.

The browser video retains all 2,472 frames at 24 fps, resized to 720×1280,
with the original AAC packets copied unchanged. Its 14.8 MiB size fits the
existing 16 MiB object limit. The native 1080×1920 master stays in Izzi.

To reproduce the proxy (FFmpeg) and package (Python Markdown, ReportLab and
Liberation Mono required), choose a temporary output directory:

```sh
hlt_work=$(mktemp -d)
hlt_video=/home/bkoz/src/izzi/outputs/here-lies-trouble/stage-4-20261026-option-b-v3/review/here-lies-trouble-stage-4-103s.mp4
ffmpeg -y -i "$hlt_video" -map 0:v:0 \
  -vf scale=720:1280:flags=lanczos -c:v libx264 -preset medium \
  -b:v 1020k -pix_fmt yuv420p -threads 4 \
  -pass 1 -passlogfile "$hlt_work/pass" -an -f null /dev/null
ffmpeg -y -i "$hlt_video" -map 0:v:0 -map 0:a:0 \
  -vf scale=720:1280:flags=lanczos -c:v libx264 -preset medium \
  -b:v 1020k -pix_fmt yuv420p -threads 4 \
  -pass 2 -passlogfile "$hlt_work/pass" -c:a copy -movflags +faststart \
  "$hlt_work/stage-4.review.mp4"
python3 scripts/publish-hlt-stage4.py --approve PROJECT-APPROVED \
  --izzi-root /home/bkoz/src/izzi --video-proxy "$hlt_work/stage-4.review.mp4"
node --test scripts/review-publication-approval.test.mjs
node scripts/update-build-manifest.mjs
node scripts/check-review-site.mjs
```

The publisher checks the frozen source hashes, full duration/frame count and
AAC packet identity. It records every published asset's hash. The FDX is a
Final Draft XML script subset, round-tripped against every source turn; it
has not been tested in the Final Draft desktop application.

The owner's October 27 request explicitly authorizes review publication of
this existing video. Its catalog grant binds the artifact ID and both media
hashes. The August visual-styling/audio production gates retain their existing
decisions; this review grant authorizes neither creative acceptance nor new
production. The validator rejects reuse of the grant for changed media.

The 19 historical provider-input findings were resolved on October 27, 2026.
All 18 originals were checksum-verified in the local Izzi archive before their
temporary public copies were removed. The full site validator now passes.

## Historical provider trials

The [August trial archive](https://situationshipin.space/review/hlt-provider-trials-archive-20260816-17/)
keeps three complete clips available: the two Griffith Park canaries and the
Runyon Canyon 30-second chain. Their 270×480 H.264/AAC review copies total
1,372,585 bytes. The Runyon copy retains the historically rejected vendor
dialogue; publication does not accept it as an episode master.

The 18 originals (127,819,062 bytes) remain outside this site at
`/home/bkoz/src/izzi/resources.rizal/here-lies-trouble/provider-input-archive/20261027/`.
The tracked Izzi receipt
`resources.static/here-lies-trouble/provider-input-archive.20261027.json`
records original and derivative hashes. `data/provider-staging.json` records
the retired public paths. Old provider-input URLs intentionally return 404.

Rebuild the cataloged pages from the saved proxies and verified archive:

```sh
node scripts/publish-provider-history.mjs --approve PROJECT-APPROVED \
  --izzi-root /home/bkoz/src/izzi \
  --proxy-dir /home/bkoz/src/izzi/outputs/provider-input-retirement/20261027
node scripts/update-build-manifest.mjs
node scripts/check-review-site.mjs
```

## Temporary provider inputs

Use `scripts/stage-provider-input.mjs` for every new provider input. It archives
the exact bytes outside the published repository before creating the public
copy, records an owner, purpose, job, checksum and expiry, and validates the
whole site. A failed check rolls back public changes while keeping the archive.
PNG, JPEG, WebP, MP4 and MP3 are supported; WAV remains local. Inputs count
against the existing 16 MiB file and shared 192 MiB payload limits.

For an already authorized provider job, prepare the input and record submission
intent before sending the request. Choose a fresh asset ID for each consuming
job and keep the same idempotency key when retrying an ambiguous submission:

```sh
provider_archive=/home/bkoz/src/izzi/resources.rizal/here-lies-trouble/provider-input-archive
node scripts/stage-provider-input.mjs stage \
  --source /path/to/frame.jpg --id hlt-job-009-input --owner here-lies-trouble \
  --purpose 'Continuity frame for job 009' --job hlt-stage4-job-009 \
  --archive-root "$provider_archive" --ttl-hours 24
node scripts/stage-provider-input.mjs submit \
  --id hlt-job-009-input --idempotency-key stable-job-009-request-key
# Commit/push the returned paths and verify the live hash before provider use.
node scripts/stage-provider-input.mjs attach \
  --id hlt-job-009-input --task-id actual-provider-task-id
# After the provider confirms completion, failure or cancellation:
node scripts/stage-provider-input.mjs finish \
  --id hlt-job-009-input --status completed --archive-root "$provider_archive"
# Commit/push the retirement and verify the former URL returns 404.
```

The CLI changes this checkout; it does not submit provider jobs or push Git.
Izzi's pilot producer integrates these commands with checked commits, pushes,
live hash verification and post-job removal. It stages continuation frames only
when the next segment starts. Final frames and frames held at a credit gate
remain local. Configure its `pilot.site_repo` to a current site checkout;
`provider_archive_root` and `provider_input_ttl_hours` are optional overrides.

The default lifetime is 24 hours, with a seven-day maximum. Run
`node scripts/stage-provider-input.mjs expire --archive-root "$provider_archive"`
to retire expired inputs that were never submitted. Inputs marked `submitting`
or `submitted` require an explicit terminal job result; an HTTP timeout does
not prove failure. Resolve those jobs and use `finish`, retaining the archive.
Expiry is checked on each CLI operation and deployment, not by a scheduled
deletion service. An expired unresolved input blocks deployment until resolved.

GitHub Pages runs both safeguard test suites and the full site validator before
Jekyll builds or uploads a deployment. Locally, run the same checks:

```sh
node --test scripts/review-publication-approval.test.mjs scripts/provider-staging.test.mjs
node scripts/update-build-manifest.mjs
node scripts/check-review-site.mjs
```

## Hamonshū V2 source categories

| Review packet | Inspected scans | Graphic water crops | Text-only exclusions |
| --- | ---: | ---: | --- |
| [Book 1](https://situationshipin.space/review/hamonshu-v2-book1/) | 29 | 165 | Scan 002 |
| [Book 2](https://situationshipin.space/review/hamonshu-v2-book2/) | 28 | 154 | None |
| [Book 3](https://situationshipin.space/review/hamonshu-v2-book3/) | 29 | 156 | Scan 028 |

The 475 graphic water forms have neutral book/scan/segment filenames and no
assigned categories. Reviewers name their own groups, add notes, and download
a JSON file for each book. Drafts stay in that browser, separately for each
book; loading a review replaces its current draft. Return the file to Benjamin
for applying the categories in Izzi. Synthesis waits for human category review.

Each packet includes 1600-pixel review JPEGs, 28 source-location overlays, and
seven contact sheets. Writing examples are excluded. Full-resolution PNG crops
remain local in Izzi. The crop plan, source hashes, masks, and preview hashes
travel with each packet; categories are tied to that exact book and crop plan.
Book 2 includes cross-gutter compositions and overlapping samples. Book 3
includes folded water-pattern ribbons and two masked scroll designs.

Rebuild from a verified Izzi crop packet (Python and Pillow required):

```sh
python3 scripts/publish-hamonshu-crops.py --volume 2 \
  --izzi-root /home/bkoz/src/izzi --izzi-commit <40-hex-source-commit>
node scripts/update-build-manifest.mjs
node scripts/check-review-site.mjs
```

Use `--volume 1`, `2`, or `3`; the default is Book 1. Publishing one volume
preserves the other books and their draft identities. The publisher writes
this checkout; commit and push to deploy. Supporting assets are included in
the same 256 MiB site payload limit as catalog images, with a 16 MiB per-file
limit. In Izzi, `scripts/apply-hamonshu-categories.py` selects the book from the
returned JSON and previews folder moves; `--apply` performs the selected review.
It rejects a mismatched book or crop plan, even with a directory override.
Different reviewers' files are reviewed separately before choosing categories.

## Publishing a new video proof

Put a video up for review with one approval-gated command. The canonical
source stays private; the script publishes a bounded `.mp4` proxy (site
policy: ≤ 16 MiB, no MKVs in the Pages tree):

```sh
node scripts/publish-video-proof.mjs \
  --approve PROJECT-APPROVED \
  --source outputs/.../cut-v1.review.mp4 \
  --source-path outputs/review/feedback/visual/.../cut-v1.review.mp4 \
  --artifact-id hlt-episode-01-cut-v1 \
  --title "Here Lies Trouble — Episode 1 — cut v1" \
  --description "What the reviewer should look at" \
  --family here-lies-trouble \
  --generation-class episode-master \
  --feedback-round neon-addict-stage-01-v2 \
  --review-scope EPISODE-01-MASTER
```

The command validates the approval gate and proxy size, computes the SHA-256
and dimensions, adds or updates the catalog entry, generates the exact review
page and manifest, refreshes the build receipt, and runs the site validator.
Use `--dry-run` to preview the plan, or pass `--render-proxy` with an `.mkv`
source to render the 360×640 proxy with ffmpeg. After the script succeeds,
commit and push the portal repository.

## Publishing a new plan review

### Duotone 111

The [Workprint 3 edit plan](review/plan-vertical-duotone-111-01-v2/)
covers the selected waiting take and the proposed café wall relief. The
film uses the v5 dialogue. The screenplay reviews below preserve the
earlier editions and their feedback.

The [revision record](https://situationshipin.space/review/duotone-111-script-revisions/) links the cleaned v2 and the directed v3. Each has its own review ID, canonical TXT, Final Draft FDX, Fountain, PDF and source ledger. The [edition files](review/media/duotone-111-01/screenplays/) are version-controlled. For a new edit, record the parent TXT hash and publish new numbered files and a new screenplay review ID. Add the comparison and links to the revision record so an earlier review still resolves to the script the reviewer read.

### Vertical production plans

Put a vertical production plan up for review with one approval-gated
command. Plans are reviewed as documents (markdown, plus an optional
special-topics PDF), and validation is graduated by plan stage so the first
draft stays cheap:

- `--stage draft` — exploratory starter markdown; provenance and payload
  bounds only.
- `--stage vertical` — requires template, segments, estimates, pilot
  options, and gates in the plan content.
- `--stage formal` — adds orchestration, and a PDF variant must carry a PASS
  special-topics house-style check recorded via `--checks`.

```sh
node scripts/publish-plan-proof.mjs \
  --approve PROJECT-APPROVED \
  --source docs/development/<vertical>/proposal_vertical_v2.md \
  --source-path docs/development/<vertical>/proposal_vertical_v2.md \
  --artifact-id plan-vertical-<slug>-v2 \
  --title "<Vertical> — proposed vertical v2" \
  --description "What the plan reviewer should confirm" \
  --family <family> \
  --feedback-round plan-v2 \
  --stage vertical \
  --pdf docs/development/<vertical>/proposed_vertical_v2.pdf \
  --checks docs/development/<vertical>/plan-vertical-checks.json
```

Use `--dry-run` to preview the plan. A `KEEP` on the formal plan unlocks the
draft loop for that vertical; a `KEEP` on an earlier stage advances the plan,
never production.

## Published payload policy

Only allowlisted thumbnails, filmstrips, compact proofs, bounded plan
documents (markdown/PDF), and metadata belong in the Pages tree. Each artifact
in `data/review-items.json` carries its Izzi source path, byte size,
dimensions, and SHA-256. Full episode media requires a separate storage, cost,
privacy, and publication decision.

Technical publication does not imply human acceptance or baseline promotion.


## Current Cartofreako atlas-optional review

The [November 17 review round](https://situationshipin.space/review/cartofreako-atlas-optional-20261117/)
implements [issue #83](https://github.com/bdekoz/situationshipin.space/issues/83):
all World/Japan sheets from the selected completed `atlas-optional` build,
using its current map presentation and separate A3 legend/source sheets.
It contains **80 subjects, 151 maps and 151 legends**, for **302 sheets**.
There are 80 World views and 71 Japan views. Nine optional World/India
variants contribute their World sheets; no Japan view is fabricated.

The source is the validated November 11 data edition, completed November 13.
The preparer verifies the selected build pointer, full-build receipt,
validation reports, style/catalog fingerprints and every selected SVG and
PNG/PDF hash. Atlas PNG masters and optional print PDFs supply lossless,
up-to-3840-pixel WebP review images with 960-pixel thumbnails. The source
observation dates and original build revision remain distinct from the
publication date and checkout revision. No data acquisition is performed.

Reproduce from the completed Cartofreako checkout with Python, Pillow,
Poppler and Node available:

```sh
python3 scripts/prepare-cartofreako-atlas.py \
  --cartofreako-root /home/bkoz/src/cartofreako \
  --output /tmp/cartofreako-atlas-review --jobs 2
python3 scripts/test-cartofreako-atlas.py
node --test scripts/*.test.mjs
node scripts/publish-cartofreako-atlas.mjs \
  --approve PROJECT-APPROVED --prepared /tmp/cartofreako-atlas-review \
  --collection cartofreako-atlas-optional-20261117
node scripts/update-build-manifest.mjs
node scripts/check-review-site.mjs
```

Completed preparation outputs can be reused after their source, settings,
tool version and output hashes match. Publication requires a fresh
collection ID for changed media. Map and legend pages have separate
hash-bound reviews, geographic filters count the actual available sheets,
and the combined download records each sheet's kind. The October 30 gallery,
all its media and individual review identities remain available as the
previous round; it links forward to the new collection. Its saved feedback
is not reassigned to revised images.

The shared payload cap is **640 MiB**, increased from 272 MiB for this
explicitly requested complete revision while preserving prior reviews.
The **16 MiB per-object cap** is unchanged. The measured full-site payload
is recorded in `data/build-manifest.json` and enforced by the site checker.

## Earlier Cartofreako / Setouchi 2028 plates

The [world/Japan review gallery](https://situationshipin.space/review/cartofreako-setouchi-2028-20261030/)
contains the earlier 38 subjects and 76 plates from the October delivery.
Each subject pairs a world plate with its Japan companion, including separate
1080p/4K and 720p/SD native swarm plates. Review images are 3840-pixel lossless
WebP derivatives of checksum-verified 300 dpi PNG masters. The gallery uses
960-pixel thumbnails, search, geographic filters, individual review pages and
one download for collection notes plus all saved plate feedback.

Rebuild from a complete local delivery (Python, Pillow and Node required):

```sh
python3 scripts/prepare-cartofreako-plates.py \
  --cartofreako-root /home/bkoz/src/cartofreako \
  --output /tmp/cartofreako-review-packet
node scripts/publish-cartofreako-plates.mjs \
  --approve PROJECT-APPROVED --prepared /tmp/cartofreako-review-packet \
  --collection cartofreako-setouchi-2028-20261030
node scripts/update-build-manifest.mjs
node scripts/check-review-site.mjs
```

Use a new dated collection ID for a new review round. The publisher registers
one collection in Proofs, with all 76 individual pages linked inside it. Source
repository/commit, delivery-manifest hash, original PNG hashes and published
image hashes travel with the packet. Full-size print masters stay in the
Cartofreako delivery. The site payload limit is 256 MiB, raised from 192 MiB
for this requested collection; the 16 MiB per-object limit is unchanged.


## Complete Here Lies Trouble listening review

The October 30 project-owner instruction requests the complete canonical
draft-four audio for listening and script improvement. The review publishes
a 52:35.375 MP3 (24 kHz mono, 40 kbit/s, 15,777,591 bytes), derived without
text edits or time stretching from the unchanged four-voice dialogue master.
The full lossless WAV remains local. The matching screenplay is linked on
the listening page; creative acceptance remains unreviewed.

This bounded addition raises the shared payload limit from 256 to 272 MiB;
the 16 MiB per-file limit remains. The prior Cartofreako publication is
preserved. Refresh the build manifest and run the site checker before push.
