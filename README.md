# gprop + preprop — Code Visual

A self-contained interactive code explainer for Prof. Malandra’s lab at the University at Buffalo. Includes 15 walkthrough sections and a 49-entry source-file explorer covering preprocessing, RF simulation, the six-model synthetic ML demo, historical weather-model results, and proposed residual correction.

## Deploy to Vercel

1. In Vercel, choose **Add New → Project** and import `Art200507/Gprop_visual`.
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

Then open `http://localhost:8080`. CSS, JavaScript, diagrams, charts, and fonts use no CDN or external assets. Source-reference links need internet access, and the gprop links may require repository membership.

## What is included

- `index.html`: the complete page, including styles and JavaScript.
- `vercel.json`: static hosting configuration.
- `.vercelignore`: excludes documentation and archives from the deployment.
- `.gitignore`: excludes Vercel local metadata and macOS files.

The page separates implemented code, the synthetic demo, historical weather-study results, and proposed integration. Illustrative heatmaps and animations are not experimental results. Historical metrics are labeled with their provenance; unavailable metrics remain N/A. The current local ML reporting changes are labeled as a working-copy snapshot, distinct from the linked base commit.

## Review performed

The page was reviewed against the source code and checked in Chrome at desktop, 390px and 360px widths. Review included interactive controls, reduced motion, keyboard navigation, mobile text clipping, HTML download/reopen behaviour, and scientific/source-reference corrections. Safari, Firefox, physical devices, and real screen-reader testing remain unverified.
