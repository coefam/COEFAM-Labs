# COEFAM — Smart Manufacturing Labs

Runnable Jupyter labs for COEFAM's Smart Manufacturing training programme.
The student notebooks are designed to run in **Google Colab** without a local installation.

## Student access

Once GitHub Pages is enabled, the central student landing page will be:

`https://coefam.github.io/COEFAM-Labs/`

It links to the Google Colab Lab Hub and the browser-based production-line simulator.

## Start here — the Lab Hub

Open **`index.ipynb`** in Google Colab. It renders a catalogue of available labs with an **Open in Colab** link for each notebook.

[![Open the Lab Hub in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/coefam/COEFAM-Labs/blob/main/index.ipynb)

The Lab Hub is configured for the COEFAM repository. Students should open a notebook and use **File → Save a copy in Drive** before working, so their work is saved in their own Google Drive.

## Repository structure

```
COEFAM-Labs/
├─ index.html                    # COEFAM student landing page (GitHub Pages)
├─ index.ipynb                   # Lab Hub / catalogue
├─ _template/lab_template.ipynb  # template for new labs
├─ labs/                         # student-facing Colab notebooks and datasets
└─ simulators/                   # simulator tools and instructor materials
```

## Labs and simulators

- **`labs/`** contains student-facing Jupyter notebooks designed to run in Google Colab.
- **`simulators/`** contains a browser-based production-line visualizer and Python-based MQTT / OPC UA simulator components. The browser visualizer is a static HTML file and can be hosted by GitHub Pages.
- The Python MQTT / OPC UA components are instructor-run services. They require a running broker or OPC UA server and a network accessible to the class; GitHub Pages does not run these Python services.

For the Python simulator setup, start with `simulators/INSTRUCTOR_GUIDE.md`.

## Add a lab

1. Put the notebook in the appropriate folder under `labs/`.
2. Add its details and repository path to the `CATALOG` list in `index.ipynb`.
3. Commit and push the changes. The Lab Hub will include the new entry when it is rerun.

## Publishing the student hub

1. Confirm that the repository contents are approved for public student distribution.
2. Change the repository visibility to public.
3. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After GitHub Pages finishes deploying, test `https://coefam.github.io/COEFAM-Labs/` in a signed-out browser.
5. Share that landing-page link with students.

The Colab Lab Hub opens notebooks from `coefam/COEFAM-Labs` on the `main` branch.
