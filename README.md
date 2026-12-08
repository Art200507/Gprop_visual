# gprop + preprop — Code Visual

A self-contained interactive code explainer for gprop and its preprocessing pipeline. The page is organized into six top-level sections: overview and data, preprocessing, simulation, measurement comparison, ML correction and maps, and source walkthroughs. The Data Theater covers 64 Python, C and C++ files across 103 source snapshots, with 482 source-backed stages and a full-source reader. It illustrates LiDAR preprocessing, the native simulation, heatmap export, field logging and the synthetic ML correction demo.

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

## Data Theater

The walkthrough between Interactive Code and Files Explorer covers 64 Python, C and C++ files across 103 snapshots. Search by file, function or stage, or filter by language and area. The featured walkthroughs open source-backed stages for crown planes, ray materials, heatmap packaging, field logging and the synthetic ML demo.

Choose a stage from the rail or use Prev and Next. Play advances through the file, Replay repeats the current transformation, and the scrubber examines a frame within the stage. Pause freezes the frame. Use Copy link to share the selected file, revision, stage and view. Open the Ray & Material Lab in the working prop/input_parameters.c walkthrough to explore footprint intersection, upper-plane clipping, merged intervals and building-over-foliage priority. Header contracts show declarations, types and memory relationships without playback.

Full source preserves 19,279 original line positions across all variants and marks 24 withheld lines in place. Click a mapped line to jump to its stage, or use the function index to inspect supporting code. Each SHA-256 identifies the original unredacted snapshot. The HTML download includes the walkthroughs, published source and Ray & Material Lab for offline use.

The master revision is 60cf87b3e308cd608cc4048c8dd957d316b84eac. The feature snapshot is based on d5b621c9e360b81e5beff37e9e8d314a17c0b42c and includes local ML reporting snapshots. Native files default to the feature revision when available. Python files default to master when available.

The active RF path uses free-space loss and knife-edge diffraction. Reflection and terrain-only diffraction appear as library paths outside the main simulation. Geometry error is shown in metres, RF residuals in dB and RSS in dBm. Example states use synthetic inputs and browser illustrations. They report no gprop execution, model fitting or measured performance.
