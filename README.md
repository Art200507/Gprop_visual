# gprop + preprop — Code Visual

A self-contained interactive code explainer for gprop, the RF propagation simulator from the UB Malandra Lab, and its preprocessing pipeline. It has 14 sections and a 43-entry source-file explorer covering LiDAR preprocessing, the native simulation, the `heatmap.csv` export, the field logger, Bob's residual-target generator, the six-model synthetic ML demo, and the proposed measured-minus-simulated correction workflow.

## Deploy to Vercel

1. In Vercel, choose **Add New → Project** and import this repository.
2. Set the project name to `gprop-code-visual` or `malandra-lab-gprop`.
3. Use the **Other** framework preset and the repository root directory.
4. Deploy. `vercel.json` specifies no build command and serves the root directory. No install step, environment variables, backend, or database is needed.

After connecting the repository, pushes to its production branch trigger Vercel deployments. A GitHub push alone does not connect a new Vercel project.

Optional CLI deployment from an authenticated Vercel session:

```sh
vercel --prod
```

## Preview locally

Open `index.html` directly, or run:

```sh
python3 -m http.server 8080
```

Then open `http://localhost:8080`. CSS, JavaScript, diagrams, charts, and fonts use no CDN or external assets, and the page makes no network requests.

## What is included

- `index.html`: the complete page, including styles and JavaScript.
- `vercel.json`: static hosting configuration.
- `.vercelignore`: excludes documentation and archives from the deployment.
- `.gitignore`: excludes Vercel local metadata and macOS files.

## What the page covers

- **Schema.** The local `heatmap.csv` has 33 columns: 2 position keys (x, y), 1 simulated `rss`, 2 twin-quality diagnostics and 28 path descriptors. That is not 33 model predictors. Bob's `bob-restructure @ aab09f8` writes a headerless 31-column file at measured points, where column 3 is the measured − simulated residual in dB.
- **Correction target.** The proposed model learns measured − simulated (dB) and adds it back to the gprop baseline. The sensor-to-grid join, the correction model and the corrected map are proposed and drawn as such.
- **Six-model demo.** `examples/gprop_ml_demo.py` trains six regressors on 240 synthetic in-memory rows with 6 inputs. It reads no gprop files and was not run for this page.
- **Results.** No verified gprop residual-correction run metrics were found in the reviewed branch tips and tracked artifacts, so the Results section shows each model's availability and the provenance a future result must pin (data, target, inputs, split, baseline, commit). It shows no metric values.
- **Illustrations.** Heatmaps, point clouds, split maps and training animations are illustrative and are labelled that way.

Source provenance is given as copyable `commit:path:lines` references into the gprop repository (for example `d5b621c:prop/prop.c:266-279`). The page has no hosted repository links. To open a reference, run `git show <commit>:<path>` in a gprop checkout.

## Script Walkthroughs

Section 12 sits between Interactive Code and Files Explorer. It provides interactive steppers for all 15 unique Python scripts reviewed across gprop master and the local feature snapshot: 23 revision variants, 153 logical stages, and 1,837 exact displayed source lines.

Select a script and revision, use Prev/Next or click a flow node, and compare the Code, Data and Plain English panels. The active source line is yellow, completed stages are green, and data states are explicitly illustrative rather than live execution. Each stage shows its snapshot SHA-256, real line numbers and a copyable commit reference. Local uncommitted snapshots show their base commit instead.

The master revision reviewed is `60cf87b3e308cd608cc4048c8dd957d316b84eac`. The feature snapshot is based on `d5b621c9e360b81e5beff37e9e8d314a17c0b42c`, with local ML reporting changes. These are separate revisions, not a merged runtime.

## Review performed

The page was checked in Chrome at desktop width and in 390px and 360px viewports. The checks covered every interactive control, all walkthrough steps, keyboard navigation, the no-JavaScript fallback, the HTML download, and source fidelity against the reviewed snapshots. Safari, Firefox, physical devices, and real screen-reader testing remain unverified.
