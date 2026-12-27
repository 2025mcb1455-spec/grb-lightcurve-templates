# Gamma-Ray Burst (GRB) Light Curve Templates

Automated acquisition and hierarchical clustering of **NASA Swift/BAT** 1-second Gamma-Ray Burst (GRB) light curves—filtered for bright bursts jointly observed by **AstroSat**—to construct a library of **50 representative morphological templates**.

---

## Project Resources & Data Sources

| Resource | Description | Link |
| :--- | :--- | :--- |
| **NASA Swift GRB Table** | Master archive of all Swift-detected GRBs (BAT, XRT, UVOT, redshift, other observatories) | [Swift GRB Table](https://swift.gsfc.nasa.gov/archive/grb_table/table.php?obs=Swift&year=All+Years&restrict=none&grb_time=1&grb_trigger=1&other_obs=1&redshift=1&host=1&comments=1&references=1&bat_ra=1&bat_dec=1&bat_t90=1&bat_fluence=1&xrt_ra=1&xrt_dec=1&xrt_first_obs=1&xrt_early_flux=1&uvot_ra=1&uvot_dec=1&uvot_first_obs=1&uvot_vmag=1) |
| **Full GRB Master Sheet** | Compiled spreadsheet of Swift GRBs | [Google Sheets — All GRBs](https://docs.google.com/spreadsheets/d/1Ugnj0rGIwzPX7HNHN3F5H7-LocH7eGVEaOVwTThQNF4/edit?usp=sharing) |
| **Selected AstroSat & Bright GRBs** | Shortlisted bright GRBs also detected by AstroSat | [Google Sheets — Filtered GRBs](https://docs.google.com/spreadsheets/d/1jfEGXwO0TvrIbCt845zTEkkvONPeLnY8Y-8SbQCz1hA/edit?gid=0#gid=0) |
| **Swift BAT GRB Catalog** | Source of 1-second ASCII light curve data (`1s_lc_ascii.dat`) | [Swift BAT GRB Catalog](https://swift.gsfc.nasa.gov/results/batgrbcat/) |
| **Project Presentation** | Slide deck summarizing the project, selection, and results | [Canva Slides](https://www.canva.com/design/DAHAe59wJ6s/Et_A27jNZzizib_l21NruQ/edit) |
| **Full Template Catalog (PDF)** | All 50 templates + Ward linkage dendrogram | [Final_50_Templates.pdf](Final_50_Templates.pdf) |

---

## Pipeline Overview

### 1. Target Selection
1. Collected the full list of Swift-detected GRBs from the [NASA Swift GRB Table](https://swift.gsfc.nasa.gov/archive/grb_table/table.php?obs=Swift&year=All+Years&restrict=none&grb_time=1&grb_trigger=1&other_obs=1&redshift=1&host=1&comments=1&references=1&bat_ra=1&bat_dec=1&bat_t90=1&bat_fluence=1&xrt_ra=1&xrt_dec=1&xrt_first_obs=1&xrt_early_flux=1&uvot_ra=1&uvot_dec=1&uvot_first_obs=1&uvot_vmag=1).
2. Filtered the catalog by **brightness** and restricted to bursts also caught by **AstroSat**, resulting in a shortlist of 99 target GRBs.

### 2. Automated Data Download (`download.ipynb`)
- Queries the [Swift BAT GRB Catalog](https://swift.gsfc.nasa.gov/results/batgrbcat/) for each target GRB.
- Parses the `data_product/` directory page to locate each burst's numbered `*-results` folder and downloads `lc/1s_lc_ascii.dat`.
- Includes retry handling for slow/reset connections and polite request pacing.
- Saves the downloaded 1-second ASCII light curves into `Swift_LightCurves/` (**88 GRBs** successfully retrieved).

### 3. Preprocessing & Template Generation (`templates.ipynb`)
Each light curve in `Swift_LightCurves/` is processed through the following steps:
1. **Peak Alignment & Windowing**: Identifies the peak count rate (filtering out bursts with peak `< 0.01`) and slices a **60-second window** (`10` bins pre-peak, `50` bins post-peak), zero-padding edges if needed.
2. **Background Subtraction**: Subtracts the minimum value within the window.
3. **Smoothing**: Applies a 1D Gaussian filter (`sigma = 2`) to suppress high-frequency Poisson noise while preserving pulse morphology.
4. **Normalization**: Scales each burst so its peak equals `1.0`.
5. **Hierarchical Clustering**: Clusters the 88 normalized light curves using **Ward's linkage** with Euclidean distance (`scipy.cluster.hierarchy`) into **50 templates** (26 multi-member clusters and 24 unique/singleton profiles), sorted by cluster size.
6. **Outputs**: Saves the numerical templates to `final_templates.npy` and exports a multi-page PDF report (`Final_50_Templates.pdf`).

---

## Results Preview

### Ward Linkage Dendrogram (88 GRBs)
![Clustering Dendrogram](assets/dendrogram.png)

### Top 6 Most Common GRB Templates
Red curves indicate multi-member clusters (averaged pulse shapes); blue curves in the full PDF represent unique singleton morphologies.

![Top 6 GRB Templates](assets/top_templates.png)

See [Final_50_Templates.pdf](Final_50_Templates.pdf) for all 50 templates.

---

## Repository Structure

```text
.
├── download.ipynb            # Downloads 1s ASCII light curves from NASA Swift/BAT
├── templates.ipynb           # Preprocesses, clusters, and generates the 50 GRB templates
├── Final_50_Templates.pdf    # Full visual catalog (dendrogram + all 50 templates)
├── Swift_LightCurves/        # 88 downloaded Swift/BAT 1s ASCII light curve files (.txt)
├── assets/                   # Preview plots rendered for documentation
│   ├── dendrogram.png
│   └── top_templates.png
├── requirements.txt          # Python dependencies
└── .gitignore
```

---

## Getting Started

### Prerequisites
- Python 3.9+
- Jupyter Notebook / JupyterLab (or VS Code with the Jupyter extension)

### Installation
```bash
git clone https://github.com/2025mcb1455-spec/grb-lightcurve-templates.git
cd grb-lightcurve-templates
pip install -r requirements.txt
```

### Usage
1. **(Optional) Re-download light curves**: Open and run `download.ipynb` to fetch fresh 1-second ASCII light curves from NASA Swift/BAT into `Swift_LightCurves/`.
2. **Generate templates**: Open and run `templates.ipynb` to reproduce the clustering, generate `final_templates.npy`, and export the template catalog PDF.
