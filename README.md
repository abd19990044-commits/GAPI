# GAPI — Green Analytical Procedure Index

An interactive, browser-based **GAPI (Green Analytical Procedure Index) Chart Generator** for evaluating the greenness of analytical procedures and exporting publication-ready pictograms and assessment data.

## Live website

After GitHub Pages is enabled, the application is published at:

**https://abd19990044-commits.github.io/GAPI/**

## Features

- Interactive five-pentagon GAPI pictogram with 15 assessment criteria.
- Separate selection for quantification mode.
- Live green, yellow, red, and unselected criterion counts.
- Bidirectional interaction: select a criterion from the form or click its pictogram segment.
- Optional criterion numbers on the chart.
- Export the pictogram as a high-resolution PNG or vector SVG.
- Copy the PNG image to the clipboard where the browser supports it.
- Export all selections and summary counts to an Excel-compatible CSV file.
- Responsive layout for desktop and mobile screens.
- Runs entirely in the browser; assessment selections are not sent to a server.

## Deploy with GitHub Pages

This repository includes a GitHub Actions workflow at `.github/workflows/deploy-pages.yml`. It publishes the website automatically whenever changes are pushed to the `main` branch, and it can also be started manually from the Actions tab.

**One-time setup:**

1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Save the setting if GitHub displays a Save button.
5. Open the **Actions** tab and check the **Deploy GAPI to GitHub Pages** workflow. The first-time Pages activation must be done in repository settings by an owner or maintainer; the workflow's default token cannot create the Pages site itself.

Once the first deployment succeeds, open:

**https://abd19990044-commits.github.io/GAPI/**

Subsequent commits to `main` will update the live website automatically.

## Run locally

Download `index.html` and open it in a modern web browser. No installation, backend, or build step is required.

## Scientific reference

Płotka-Wasylka, J. (2018). A new tool for the evaluation of the analytical procedure: Green Analytical Procedure Index. *Talanta, 181*, 204–209. https://doi.org/10.1016/j.talanta.2018.01.013

## License

This project is distributed under the Apache License 2.0. See [LICENSE](LICENSE).
