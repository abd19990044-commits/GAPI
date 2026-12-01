# GAPI — Green Analytical Procedure Index

An interactive, browser-based **GAPI (Green Analytical Procedure Index) Chart Generator** for evaluating the greenness of analytical procedures and producing publication-ready pictograms and assessment reports.

## Live website

After a successful GitHub Pages deployment, the application is available at:

**https://abd19990044-commits.github.io/GAPI/**

## Features

- Interactive five-pentagon GAPI pictogram with 15 assessment criteria.
- Separate selection for quantification mode.
- Live green, yellow, red, and unselected criterion counts.
- Bidirectional interaction: select a criterion from the form or click its pictogram segment.
- Optional criterion numbers on the chart.
- Export the pictogram as a high-resolution PNG or vector SVG.
- Copy the PNG image to the clipboard where the browser supports it.
- **Export a PDF assessment report** containing the GAPI pictogram, assessment summary, and selected criterion options.
- Export all selections and summary counts to an Excel-compatible CSV file.
- Responsive layout for desktop and mobile screens.
- Runs entirely in the browser; assessment selections are not sent to a server.
- PDF generation uses native, dependency-free PDF output and works offline.

## Deploy with GitHub Pages

The repository uses a GitHub Actions workflow at `.github/workflows/deploy-pages.yml`. It automatically publishes updates pushed to the `main` branch and supports manual runs from the Actions tab.

The workflow uses two separate jobs:

1. **Prepare website artifact** checks out the repository and uploads the static website files.
2. **Deploy website** waits for the build job to finish, allows the artifact listing to settle, and deploys the uploaded artifact.

This separation avoids the artifact-visibility race that can occur when upload and deployment run consecutively in the same job.

### One-time setup

1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Save the setting if GitHub displays a Save button.
5. Open the **Actions** tab and confirm that **Deploy GAPI to GitHub Pages** completes successfully.

The first-time Pages activation must be performed in repository settings by an owner or maintainer.

Once the first deployment succeeds, open:

**https://abd19990044-commits.github.io/GAPI/**

Subsequent commits to `main` will update the live website automatically.

## Run locally

Download `index.html` and open it in a modern web browser. No installation, backend, or build step is required.

## Scientific reference

Płotka-Wasylka, J. (2018). A new tool for the evaluation of the analytical procedure: Green Analytical Procedure Index. *Talanta, 181*, 204–209. https://doi.org/10.1016/j.talanta.2018.01.013

## License

This project is distributed under the Apache License 2.0. See [LICENSE](LICENSE).
