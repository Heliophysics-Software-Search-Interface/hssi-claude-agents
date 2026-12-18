# HSSI Metadata Extraction Results

**HSSI Software ID:** a74cb76b-da08-4412-817f-3240e52c5dde
**Repository:** https://github.com/HinodeXRT/xrtpy
**Source Revision:** f3e6080f4bd9961a52d912cfd82cddb2b7e382b9 (branch `main`, 2026-12-17)
**Extraction Date:** 2026-12-18
**Validation Date:** 2026-12-18
**Validation Status:** PASS

---

## Section 1: Basic Information

### 1. Submitter (MANDATORY)
- **Submitter Name:** Joy Velasquez
- **Submitter Email:** joy.velasquez@cfa.harvard.edu
- **Source:** Submitter of record in HSSI (ORCID 0009-0005-4804-0946).
- **Note:** The earlier duplicate HSSI submission of the same software was made by Shawn A. Polson
  (shawn.polson@lasp.colorado.edu); the submitter of record for this entry is unchanged.

### 2. Persistent Identifier (RECOMMENDED)
- **Value:** https://doi.org/10.5281/zenodo.13157913
- **Source:** Live HSSI; the Zenodo **concept** DOI of the manually uploaded deposit 13157914
  (`version 0.4.1`, 2024-08-08). DataCite reports `conceptdoi = 10.5281/zenodo.13157913` for record
  13157914, and the DOI resolves.
- **Two software concepts exist; the project's own files cite this one (rule 7).** Since v0.5.0 the
  GitHub–Zenodo integration has deposited XRTpy's releases under a second concept,
  https://doi.org/10.5281/zenodo.15177687, whose deposits are titled `HinodeXRT/xrtpy: …` and
  each carry `IsSupplementTo https://github.com/HinodeXRT/xrtpy/tree/<tag>`: v0.5.0 (15177688),
  v0.5.1-pre (15931844), v0.5.1 (19700033), v0.5.2-pre (21502172) and v0.6.0 (25340389). The README at
  v0.6.0 (`ad4a989b`) still cites only the manual deposit: its DOI badge and its Citation section point
  at the version DOI https://doi.org/10.5281/zenodo.13157914, a version of 13157913. Rule 7 therefore
  keeps 13157913; 15177687 is the considered alternative, to revisit if the project's citation guidance
  moves to it. The integration concept's version DOIs are what Field 12 records.
- **Superseded claim.** An earlier revision of this file stated that Zenodo GitHub archiving stopped
  after v0.4.1, so that no later release had a version DOI. It had checked only concept 13157913, whose
  sole version is 13157914; the later deposits sit under the separate integration concept above.
- **Note:** the README badge pointing at version DOI 13157914 is not evidence of drift; the concept DOI
  is the Field 2 form of that citation.

### 3. Code Repository (MANDATORY)
- **Value:** https://github.com/HinodeXRT/xrtpy
- **Source:** Live HSSI; `pyproject.toml` `urls.Repository`; git remote. URL resolves.

### 4. Software Functionality (RECOMMENDED)

The set below is supported by a direct audit of `xrtpy/`
(`response/`, `image_correction/`, `util/`, `response/tools/`, and since v0.6.0
`xrt_dem_iterative/`), the shipped sphinx-gallery examples (`examples/`, wired in via `docs/conf.py`
`examples_dirs = ../examples`), the docs, and the JOSS
paper. Eleven of the values were also present in an earlier duplicate HSSI submission of the same
software. The DEM solver added in v0.6.0, and the values it bears on (2, 8, 10, 15 and 18), were read at the
`v0.6.0` tag (`ad4a989b`).

- Data Processing and Analysis
- Data Processing and Analysis:Analysis
- Data Processing and Analysis:Calibration
- Data Processing and Analysis:Image Processing
- Data Processing and Analysis:Data Access and Retrieval
- Data Processing and Analysis:Data Reduction
- Data Visualization
- Data Visualization:Line Plots
- Mission-related
- Mission-related:Analysis
- Mission-related:Calibration
- Mission-related:Instrument Response
- Mission-related:Instrumentation
- Mission-related:Science Data Processing
- Models and Simulations
- Models and Simulations:Observatory/Instrument Models
- Models and Simulations:Physics-Based
- Models and Simulations:Forward-Fitting

All four required bare parents are present.

**Per-value justification:**

1. **Data Processing and Analysis** — required bare parent for values 2–6.
2. **Data Processing and Analysis:Analysis** — `xrtpy.response.temperature_from_filter_ratio`
   derives electron temperature and volume emission measure maps from an XRT image pair
   (`_derive_temperature`) with propagated uncertainties (`calculate_TE_errors`). Documented in
   `docs/getting_started.rst` "Deriving Temperature and Emission Measure". Since v0.6.0,
   `xrtpy.xrt_dem_iterative.XRTDEMIterative` infers the differential emission measure DEM(T) from
   multi-filter XRT intensities (`solve`, with optional Monte Carlo uncertainty runs), documented on
   `docs/dem_overview.rst`.
3. **Data Processing and Analysis:Calibration** — `EffectiveAreaFundamental` computes
   time-dependent effective areas including CCD and filter contamination-layer transmission
   (`contamination_on_CCD`, `_CCD_contamination_transmission`,
   `_filter_contamination_transmission`); `TemperatureResponseFundamental` converts to
   DN cm^5 s^-1 pix^-1 using CCD gain and eV-per-electron (`ccd_gain_right`, `ev_per_electron`).
   Contamination calibration files are updated per release (`docs/changelog/0.5.1.rst`: CCD
   contamination files updated through 2026-02-22).
4. **Data Processing and Analysis:Image Processing** — `xrtpy.image_correction.deconvolve`
   performs Richardson–Lucy PSF deconvolution via FFT (`_richardson_lucy_deconvolution`,
   `_fft_2dim_convolution`); `xrtpy.image_correction.remove_lightleak` subtracts visible
   stray light from synoptic composite images; `_rebin_psf` applies
   `sunpy.image.transform.affine_transform` and `sunpy.image.resample.resample`.
5. **Data Processing and Analysis:Data Access and Retrieval** — `xrtpy/util/filename2repo_path.py`
   resolves an XRT filename to its URL in the CfA XRT archive (Level 1, Level 1 Qual,
   Level 2 Synoptics composites, Level 2 grade maps, JPEG2000), default
   `urlroot="https://xrt.cfa.harvard.edu/"`. `xrtpy/util/make_exposure_map.py` then calls
   `astropy.utils.data.download_file` on those URLs. `deconvolve` and `remove_lightleak` use
   `sunpy.data.manager.require` to fetch PSF (`PSF560.fits`, `PSF1000.fits`) and light-leak
   (`term_p*.fits`) calibration files from the SolarSoft mirrors in `xrtpy.util.SSW_MIRRORS`.
   Users call these functions to obtain data, so this is a user-facing capability.
6. **Data Processing and Analysis:Data Reduction** — `temperature_from_filter_ratio(binfac=...)`
   spatially bins image pairs via `sunpy.image.resample.reshape_image_to_4d_superpixel` explicitly
   to reduce photon noise; `_rebin_psf` downsamples the 2048x2048 PSF to the image `chip_sum`;
   `Te_err_threshold` / `photon_noise_threshold` masks pixels failing quality thresholds.
7. **Data Visualization** — required bare parent for value 8.
8. **Data Visualization:Line Plots** — since v0.6.0 the package draws line plots itself:
   `XRTDEMIterative.plot_dem()` and `plot_dem_mc()` (`xrtpy/xrt_dem_iterative/dem_solver.py`) plot the
   solved DEM and its Monte Carlo ensemble as step curves (`ax.step`) against log T with matplotlib.
   The gallery's line plots (`examples/effective_area.py`, effective area versus wavelength;
   `examples/temperature_response.py`, temperature response versus log10(T), the JOSS Figures 1 and 2)
   show the same kind of output but are not themselves the evidence (rule 4).
9. **Mission-related** — required bare parent for values 10–14. XRTpy is a Hinode/XRT
   mission-instrument tool authored by the XRT team at the Center for Astrophysics, not a
   general-purpose utility that happens to read XRT files.
10. **Mission-related:Analysis** — mission-specific science analysis of XRT observations:
    temperature/emission-measure diagnostics of the corona from XRT filter pairs and, since v0.6.0, DEM
    inference from XRT multi-filter intensities (`XRTDEMIterative`).
11. **Mission-related:Calibration** — implements the XRT instrument calibration chain described in
    the SolarSoft XRT Analysis Guide, validated against the IDL reference outputs in
    `xrtpy/response/tests/data/` and generated by `IDL_scripts/IDL_test_scripts/*.pro`.
12. **Mission-related:Instrument Response** — `EffectiveAreaFundamental` and
    `TemperatureResponseFundamental` are the XRT instrument-response computation, driven by the
    mission channel file `xrtpy/response/data/xrt_channels_v0017.genx`. The response is computed from
    component physics rather than read from a lookup table: `_transmission_equation` builds a complex
    refractive index `(1-delta) + i*beta` from `xrtpy/response/data/n_DEHP.txt`, computes
    `_angular_wavenumber_CCD` and `_filter_contamination_angular_wavenumber` from the graze angle and
    wavelength, and folds mirror reflectivity, filter transmission and CCD response together;
    `TemperatureResponseFundamental` then folds that with CHIANTI emission spectra (`integration`).
13. **Mission-related:Instrumentation** — `xrtpy.response.channel` provides an object model of XRT
    hardware: `Geometry` (focal length, aperture area), `EntranceFilter`, `Mirror` (graze angle,
    reflectivity), `Filter` (material, thickness, mesh transmission), `CCD` (gain left/right, full
    well, pixel size, eV per electron), and `Channel` over the 14 XRT filter configurations.
14. **Mission-related:Science Data Processing** — XRTpy consumes Hinode/XRT Level 1 images and
    Level 2 synoptic composites and produces higher-level derived science products (temperature,
    emission measure and uncertainty maps; deconvolved images; light-leak-corrected images), each
    returned as an `XRTMap` with updated FITS `HISTORY` provenance.
15. **Models and Simulations** — required bare parent for values 16–18.
16. **Models and Simulations:Observatory/Instrument Models** — the `Geometry`/`EntranceFilter`/
    `Mirror`/`Filter`/`CCD`/`Channel` class hierarchy is a reusable model of the XRT instrument,
    parameterized by the SolarSoft GENX channel model version 17.
17. **Models and Simulations:Physics-Based** — temperature response is computed from a physical
    emission model: CHIANTI v10 atomic emission spectra (coronal, hybrid, photospheric abundance
    sets in `xrtpy/response/data/chianti_emission_models/`) integrated against effective area, solid
    angle per pixel and CCD quantum conversion, using `astropy.constants` (`h`, `c`) and explicit
    astropy units throughout.
18. **Models and Simulations:Forward-Fitting** — since v0.6.0, `XRTDEMIterative` forward-models the
    filter intensities from a spline-parameterized DEM folded through the XRT temperature responses
    (`response_matrix`, `_reconstruct_dem_from_knots`) and fits them to the observed intensities by
    least squares: `_residuals` gives the uncertainty-weighted residuals and `_solve_single_dem` calls
    `lmfit.minimize` on them, with Monte Carlo re-fits of perturbed intensities for uncertainties. This is
    synthetic data plus parameter optimization. An earlier revision of this file excluded the value
    because `_derive_temperature` (the filter-ratio method) inverts by lookup and interpolation, with no
    optimizer, and `lmfit` was then imported nowhere; both grounds no longer hold for the package as a
    whole, though they remain true of the filter-ratio method.

**Considered and deliberately excluded** (audit trail):
- `Data Visualization:2D Graphics` — **removed** (rules 4 and 14). HSSI held it until the v0.6.0 release
  update. Its only evidence is the gallery: `examples/remove_lightleak.py` (`xrt_map.plot`,
  `ax.imshow(diff_data)`), `examples/deconvolving.py` (side-by-side original and deconvolved maps) and
  `examples/temperature_from_filter_ratios.py` (a derived temperature map with colorbar). A sweep of
  `xrtpy/` outside its tests at `v0.6.0` and at `f3e6080f` for `imshow`, `pcolormesh`, `contour` and
  `.plot(` finds nothing; the package's only plotting is the DEM line plots of value 8. The same ground
  excludes `Data Visualization:Movies` below. Re-add it if the package itself draws image plots.
- `Models and Simulations:Instrument Response` — **removed** (rule 9). HSSI held it until the v0.6.0
  release update. It restates the capability `Mission-related:Instrument Response` (value 12) already
  carries: both rest on the same `EffectiveAreaFundamental` / `TemperatureResponseFundamental`
  computation, and the package has no other instrument-response model. `deconvolve` downloads the XRT
  PSF files from SolarSoft rather than modelling the PSF, and `XRTDEMIterative` consumes the
  temperature responses. Rule 9 names exactly this pair as a twin not to list.
- `Coordinate Transforms` / `Coordinate Transforms:Solar` — `temperature_from_filter_ratio` does
  compute `sunpy.coordinates.sun.B0` and `angular_radius` and rewrites deprecated `CTYPE1/CTYPE2`
  `SOLAR-X`/`SOLAR-Y` to helioprojective `HPLN-TAN`/`HPLT-TAN`, but this is WCS-metadata hygiene on
  output maps, not a user-facing coordinate-transformation API. `affine_transform` in `_rebin_psf`
  is a pixel-grid transform, not a coordinate-system transform.
- `Data Visualization:Movies` — `examples/sorting_data.py` builds a `MapSequence` animation and
  `docs/conf.py` sets `matplotlib_animations: True`, but the animation is entirely
  `sunpy.map.MapSequence.plot`; XRTpy contributes no animation code.
- `Data Processing and Analysis:Processing` and `Mission-related:Processing` — fully subsumed by
  Calibration / Image Processing / Science Data Processing; listing them would be redundant.
- `Mission-related:Observatory/Instrument Models` — redundant with `Mission-related:Instrumentation`
  plus `Models and Simulations:Observatory/Instrument Models`.
- `Data Processing and Analysis:Energy Spectra` — XRTpy integrates *wavelength* emission spectra for
  instrument response; it does not produce particle energy spectra.
- `Data Processing and Analysis:File Format Conversion` — XRTpy *reads* IDL SolarSoft
  `.genx`/`.geny`/`.sav` and FITS but never writes a converted format (see Field 18).
- `Data Processing and Analysis:Time Series Analysis` — time dependence is calibration
  interpolation (contamination thickness vs. date, light-leak phase selection), not analysis of
  science time series.
- `Models and Simulations:Empirical` — the monthly CCD/filter contamination tables are measured
  calibration inputs to a physics-based transmission model, not a standalone empirical model.
- `Servers and Environments:*` — no server, container, HPC or IaC component.

### 5. Related Region (RECOMMENDED)
- **Value:** Solar Environment
- **Value:** Corona
- **Source:** Live HSSI; the earlier duplicate HSSI submission carried the identical value.
  `Corona` is supported directly by `docs/about_xrt.rst:32`, which describes XRT as observing the
  solar corona at 1–10 MK; `docs/index.rst:15` and `joss/paper.md:50` independently describe
  XRTpy's coronal observations and temperature diagnostics.
- **Controlled-list spellings:** `Solar Environment` and `Corona`.
- **Settled rationale for `Corona`:** It was originally declined because `Solar Environment` was
  thought to encompass it. That premise was falsified on 2026-08-25: the Region vocabulary is flat,
  so the broad value does not imply the finer one and a `Corona` filter would otherwise miss this
  entry. The domain evidence was never in dispute, and `Corona` was added by user approval while
  retaining `Solar Environment`.
- **`Photosphere` considered and deliberately declined.** The photosphere-to-corona span in
  `docs/about_xrt.rst:17` and `joss/paper.md:50` belongs to Hinode's three instruments collectively,
  not XRTpy. Its only photosphere-capable XRT channel is G-band, which XRTpy explicitly does not
  support (`docs/getting_started.rst:207`; `docs/about_xrt.rst:67`).

### 6. Authors (MANDATORY)

**Author set: 8 authors.** Authors 7 and 8 are supported by the repository's explicit
`pyproject.toml` authorship declaration in addition to their contribution history.

**Author 1: Will Barnes**
- **Author Identifier:** https://orcid.org/0000-0001-9642-6089
- **Affiliations:**
  - American University — https://ror.org/052w4zt36
  - Department of Physics, American University — (no ROR)
  - Goddard Space Flight Center — https://ror.org/0171mag52
  - United States Naval Research Laboratory — https://ror.org/04d23a975
- **Source:** Live HSSI (4 affiliations). The 2025-10-09 canonical file had only 2 (American
  University, Goddard Space Flight Center). ROR `https://ror.org/04d23a975` supports the
  `United States Naval Research Laboratory` affiliation rather than the shorter form
  `Naval Research Laboratory`.
- **Note:** `joss/paper.md` gives the fuller form "Will T. Barnes". Not applied because the HSSI
  name is not wrong, and the fuller form is not necessary to distinguish the author.

**Author 2: Nicholas A. Murphy**
- **Author Identifier:** https://orcid.org/0000-0001-6628-8033
- **Affiliations:**
  - Center for Astrophysics Harvard & Smithsonian — https://ror.org/03c3r2d17
  - Smithsonian Astrophysical Observatory — https://ror.org/04mh52z70
  - Smithsonian Institution — https://ror.org/01pp8nd67
- **Source:** Live HSSI; matches `joss/paper.md` ("Nicholas A. Murphy", ORCID confirmed).
- **Note:** Supersedes the 2025-10-09 canonical file's "Nicholas Murphy" — live already carries the
  correct middle initial as published in JOSS. `pyproject.toml` lists him as "Nick Murphy" at
  `v0.6.0` (an earlier revision misspelled it "Nick Murpy"); the stored JOSS form is kept.

**Author 3: Katharine Reeves**
- **Author Identifier:** https://orcid.org/0000-0002-6903-6832
- **Affiliations:**
  - Center for Astrophysics Harvard & Smithsonian — https://ror.org/03c3r2d17
  - Smithsonian Astrophysical Observatory — https://ror.org/04mh52z70
  - Smithsonian Institution — https://ror.org/01pp8nd67
- **Source:** Live HSSI. Supersedes the 2025-10-09 canonical file, which carried DataCite's
  unnormalized "Harvard-Smithsonian Center for Astrophysics" with no ROR; live already resolves it
  to the ROR-backed `Center for Astrophysics Harvard & Smithsonian`.
- **Note:** `joss/paper.md` gives "Katharine K. Reeves". Not applied (see Author 1 note).

**Author 4: Jonathan Slavin**
- **Author Identifier:** https://orcid.org/0000-0002-7597-6935
- **Affiliation:** Center for Astrophysics Harvard & Smithsonian — https://ror.org/03c3r2d17
- **Source:** Live HSSI; DataCite concept-DOI creators agree (single affiliation).

**Author 5: Joy Velasquez**
- **Author Identifier:** https://orcid.org/0009-0005-4804-0946
- **Affiliations:**
  - Center for Astrophysics Harvard & Smithsonian — https://ror.org/03c3r2d17
  - Smithsonian Astrophysical Observatory — https://ror.org/04mh52z70
  - Smithsonian Institution — https://ror.org/01pp8nd67
- **Source:** Live HSSI; DataCite; `pyproject.toml`; PyHC registry contact.

**Author 6: Mark Weber**
- **Author Identifier:** https://orcid.org/0000-0001-7098-7064
- **Affiliations:**
  - Center for Astrophysics Harvard & Smithsonian — https://ror.org/03c3r2d17
  - Smithsonian Astrophysical Observatory — https://ror.org/04mh52z70
  - Smithsonian Institution — https://ror.org/01pp8nd67
- **Source:** Live HSSI; DataCite.

**Author 7: Nabil Freij**
- **Author Identifier:** https://orcid.org/0000-0002-6253-082X
- **Affiliations:**
  - Bay Area Environmental Research Institute — https://ror.org/024tt5x58
  - Lockheed Martin Solar and Astrophysics Laboratory — (no ROR)
  - SETI Institute — https://ror.org/02dxgk712
- **Source:** `pyproject.toml` `[project] authors` lists `Nabil Freij <nabil.freij@gmail.com>`;
  `git shortlog` at revision `0ef8e363` shows 35 commits, the 5th-largest contribution to the
  repository after identity-merging contributors who commit under multiple git configs (Joy
  Velasquez 243, Nicholas Murphy 120, Jonathan Slavin 75, Nicolas Trueba 36). HSSI records this
  ORCID with the affiliations above.
- **Note:** Not present in the Zenodo/DataCite creator list or the JOSS author list. Added under the
  union rule on the strength of `pyproject.toml` authorship plus sustained contribution.

**Author 8: Stuart J. Mumford**
- **Author Identifier:** https://orcid.org/0000-0003-4217-4642
- **Affiliations:**
  - Aperio Software Ltd. — (no ROR)
  - University of Sheffield — https://ror.org/05krs5044
- **Source:** `pyproject.toml` `[project] authors` lists `Stuart Mumford`; `git shortlog` shows 1
  commit (`Stuart Mumford <stuart@cadair.com>`).
- **Name rationale.** Retain the existing HSSI spelling **`Stuart J. Mumford`** (with middle
  initial), **not** the bare `Stuart Mumford` in `pyproject.toml`; the ORCID confirms that these
  names identify the same person. Contribution evidence is thinner than Author 7's (1 commit), but
  `pyproject.toml` `[project] authors` is an explicit authorship declaration by the maintainers, so
  the author is included.

**Considered and deliberately excluded — Nicolas Trueba** (audit trail): 36 merged commits across
five git configs at revision `0ef8e363`, more than either of Authors 7 and 8. Excluded because he is
absent from `pyproject.toml` `[project] authors`, the Zenodo/DataCite creator list, the JOSS author
list, and the README — i.e. from every citation-facing authority. Recorded so the omission reads as
a decision rather than an oversight. At `v0.6.0` he is still absent from `pyproject.toml` authors and
from the creators of the GitHub-integration Zenodo deposits.

**Authors declared at v0.6.0.** `pyproject.toml` `[project] authors` at `v0.6.0` lists Joy Velasquez,
Jonathan Slavin, Nick Murphy, Will Barnes, Nabil Freij and Stuart Mumford, and the v0.6.0 Zenodo deposit
(25340389) names the same six as creators; all are in the set above, so the release adds no author.
Katharine Reeves and Mark Weber remain authors through the JOSS paper and the README citation.

### 7. Software Name (MANDATORY)
- **Value:** XRTpy: A Hinode X-Ray Telescope Python Package
- **Source:** Live HSSI; identical to the DataCite/Zenodo title. **Not** identical to the published
  JOSS article title, which hyphenates it as `XRTpy: A Hinode-X-Ray Telescope Python Package`
  (Crossref `10.21105/joss.06396`, `joss/paper.md` frontmatter) — see Field 14.
- **Note:** The earlier duplicate HSSI submission used the shorter `XRTpy`, and the distribution
  name on PyPI and in `pyproject.toml` is `xrtpy`. The full descriptive title is retained as the
  submitted editorial choice and because it matches the citable publication.
- **Settled: the name is kept (rule 3).** It is a form the project uses for itself: the authors wrote
  it as the title of their manually uploaded Zenodo deposit 13157914, and the README's Citation section
  at `v0.6.0` (`README.md:46`) cites the software as "*XRTpy: A Hinode X-Ray Telescope Python Package*".
  Although the stored value equals that deposit's title, it is not a generated locator or release title
  of the kind rule 1 replaces: those are the `HinodeXRT/xrtpy: …` titles the GitHub integration
  gives the v0.5.0–v0.6.0 deposits. Do not re-propose a change to this name under rule 1.

### 8. Description (MANDATORY)
- **Value (820 characters):**

> XRTpy is a modern, open-source Python package for working with data from the X-Ray Telescope (XRT) aboard the Hinode spacecraft - that observes the Sun’s atmosphere from the photosphere to the corona. The package provides a complete set of tools for modeling the XRT instrument, computing effective areas and temperature responses, calibrating images, correcting instrumental effects such as light leaks, and improving image quality. It enables scientists to estimate key physical properties of the solar corona and to analyze XRT observations within a reproducible, Python-based workflow that integrates naturally with the broader heliophysics software ecosystem. XRTpy is designed to replace and modernize legacy IDL routines, making advanced XRT data analysis more accessible and easier to maintain for the community.

- **Source:** Live HSSI (2026-curated). The wording is retained as editorial intent, including the
  U+2019 right single quotation mark in "Sun’s".
- **Supersedes:** the 2025-10-09 canonical file, which carried the 2024 Zenodo/DataCite abstract
  ("The XRTpy Python package is a specialized tool developed for the analysis of observations…").
  The stored text is newer, better organized, and accurately reflects v0.5.x scope; the older
  abstract was also the text the earlier duplicate HSSI submission carried.

### 9. Concise Description (OPTIONAL)
- **Value (188 characters):**

> XRTpy is an open-source Python package for analyzing solar X-ray data from the Hinode X-Ray Telescope, providing modern, reproducible tools for instrument modeling and coronal diagnostics.

- **Source:** Live HSSI (2026-curated). Within the 200-character limit.
- **Supersedes:** the 2025-10-09 canonical file value
  "A Python package for analyzing data from the X-Ray Telescope (XRT) on the Hinode spacecraft.",
  which was the earlier duplicate HSSI submission's stored `conciseDescription` verbatim. It is
  *not* the `pyproject.toml` `description`, which reads "For analyzing data from the X-Ray Telescope
  (XRT) on the Hinode spacecraft." without the "A Python package" prefix.

### 10. Publication Date (RECOMMENDED)
- **Value:** 2022-09-26
- **Source:** the first public release (rule 4, anchor (a)). Tags `v0.1.0b1` and `v0.1.0` both point at a
  commit dated 2022-09-26T11:21:15-04:00, an ancestor of the pin `f3e6080f`; the GitHub releases
  `v0.1.0b1` and `v0.1.0` were published 2022-09-26T15:29Z and 15:59Z; PyPI's earliest uploads are
  `0.1.0b1` (2022-09-26T15:30Z) and `0.1.0` (2022-09-26T16:00Z). All fall on the same UTC day.
- **Superseded value: 2024-08-08.** HSSI held 2024-08-08 until the v0.6.0 release update. That is the
  DataCite `Issued` / Zenodo `publication_date` of the manual deposit 13157914 (v0.4.1), made almost two
  years after XRTpy was first released, so it dates a record rather than the software (rule 1). An
  earlier revision of this file kept it on the ground that both readings were defensible; the current
  rule treats a later deposit's mint date as never a Field 10 value.
- **Considered alternative, anchor (b):** the repository was created 2021-01-05T17:51Z and its first
  commit (`946bac89`) is dated 2021-01-05T09:51:01-08:00, the same moment. Rule 4 prefers the first
  release when a release exists, so the earlier source date is recorded but not used.

### 11. Publisher (RECOMMENDED)
- **Organization:** Zenodo
- **Publisher Identifier:** https://zenodo.org
- **Source:** Live HSSI (existing Organization row, name `Zenodo`, identifier `https://zenodo.org`);
  DataCite `publisher = "Zenodo"`. Correct per the form guidance for a GitHub–Zenodo DOI workflow.

### 12. Version (RECOMMENDED)
- **Version Number:** `v0.6.0`
- **Version Date:** `2026-12-17`
- **Version PID:** https://doi.org/10.5281/zenodo.25340389
- **Version Description:** the release body's first sentence followed by items of
  `docs/changelog/0.6.0.rst` at the `v0.6.0` tag, trimmed by whole item as *Version Description*
  below explains; the value is the text inside this fence, exactly:

```markdown
XRTpy v0.6.0 is the first release with **differential emission measure (DEM) analysis** for Hinode/XRT.

### New Features

- Introduced :class:`~xrtpy.xrt_dem_iterative.XRTDEMIterative`, a Python implementation of the IDL routine :file:`xrt_dem_iterative2.pro`. This solver uses spline-parameterized DEM curves and iterative least-squares fitting to infer the DEM from Hinode/XRT multi-filter observations. (`#367 <https://github.com/HinodeXRT/xrtpy/pull/367>`__)
- Added Monte Carlo uncertainty estimation to the DEM solver through the ``monte_carlo_runs`` parameter. Perturbed intensity realizations are used to estimate the spread in :math:`\mathrm{DEM}(T)`.
- Added support for user-supplied intensity uncertainties through the ``intensity_uncertainties`` parameter. If not provided, the default uncertainty is ``max(0.03 * intensity, 2 DN/s/pix)``, matching the IDL behavior.
- Added ``plot_dem()`` and ``plot_dem_mc()`` methods to :class:`~xrtpy.xrt_dem_iterative.XRTDEMIterative` for visualizing the base DEM solution and Monte Carlo ensemble.
- Added a ``summary()`` method to :class:`~xrtpy.xrt_dem_iterative.XRTDEMIterative` that reports the solver configuration, inputs, and results.
- Added a :file:`py.typed` marker (:pep:`561`) so that type checkers use XRTpy's type annotations. (`#475 <https://github.com/HinodeXRT/xrtpy/pull/475>`__)
- Made :mod:`xrtpy.image_correction`, :mod:`xrtpy.util` and :mod:`xrtpy.xrt_dem_iterative` available as attributes of :mod:`xrtpy` after ``import xrtpy``. (`#483 <https://github.com/HinodeXRT/xrtpy/pull/483>`__)

### Testing and Infrastructure

- Added Python 3.14 and 3.15 to the supported Python versions and continuous integration test matrix. (`#401 <https://github.com/HinodeXRT/xrtpy/pull/401>`__ and `#451 <https://github.com/HinodeXRT/xrtpy/pull/451>`__)

### Bug Fixes

- Fixed ``xrtpy.util.filename2repo_path`` raising an `AttributeError` for JPEG2000 (:file:`.jp2`) filenames, and returning URLs with backslashes on Windows. (`#478 <https://github.com/HinodeXRT/xrtpy/pull/478>`__)

### Compatibility

- Requires Python 3.11 or later.
- Added a dependency on ``lmfit``.

### Deprecations

- Support for Python 3.11 and 3.12 will be dropped in the subsequent release.
- The ``dev``, ``tests``, and ``docs`` optional dependency categories will be removed in favor of dependency groups in a subsequent release.  These extras will no longer be installable with commands like ``pip install xrtpy[dev,tests,docs]``.
```

**Number** (rules 3–4). The newest release: GitHub release `v0.6.0` (`prerelease: false`, published
2026-12-17T18:37:26Z) from tag `v0.6.0` at commit `ad4a989b374a984f2688079120e2c3f7a6e6908b`, an
ancestor of the pin `f3e6080f`; PyPI `xrtpy` 0.6.0 (`xrtpy-0.6.0-py3-none-any.whl`, uploaded
2026-12-17T18:37:49Z, not yanked); `pyproject.toml` `version = "0.6.0"` at the tag. `v0.5.1` is an
ancestor of `v0.6.0`. The stored form keeps the `v` prefix the tag and release use, the form v0.5.1 was
stored in. HSSI held v0.5.1 (released 2026-04-22) until the v0.6.0 release update. The pre-releases
`v0.5.1-pre` and `v0.5.2-pre` (PyPI `0.5.1rc0`, `0.5.2rc0`) never count (rule 2). The default branch
after the tag is versioned `0.7.0.dev0`, a development marker, not a release.

**Version Date** (rule 7). The GitHub release's UTC publication day. The PyPI upload (18:37:49Z), the
Zenodo deposit (DataCite `Issued` 2026-12-17) and the tagged commit (2026-12-17T13:17:47-05:00) fall on
the same UTC day.

**Version Description** (rules 10, 13–16). The release name is only the tag. The release body opens with
the sentence kept above and then gives only an auto-generated "What's Changed" pull-request list and a
"Full Changelog" compare link, both dropped (rule 16). The project's changelog section for the release,
`docs/changelog/0.6.0.rst` at `v0.6.0`, supplies the items, kept verbatim under the changelog's own
section headings: the RST section underlines are written as markdown `###` headings, each item's hard
line wraps are joined, and the Sphinx roles, double-backtick literals and pull-request links are left as
written. Kept (rule 14): every New Features item (the DEM solver, its Monte Carlo and uncertainty
options, its plotting and summary methods, the `py.typed` marker, the subpackages exposed on
`import xrtpy`); from Testing and Infrastructure only the item adding Python 3.14 and 3.15 support; the
one Bug Fixes item (a user-visible failure in `filename2repo_path`); both Compatibility items (the
minimum Python and the new `lmfit` dependency); both Deprecations items (they change how users install
and which Pythons work next). Dropped whole as docs, CI, build, packaging or typing housekeeping: all
four Documentation Updates items; the Testing and Infrastructure items on parallel tests, the
`uv build` backend, the publish-workflow checks, `AGENTS.md`, gallery data caching, the annotation
style, the `typecheck` session and the SPDX license metadata; and the Removals item (duplicate and
unused data files dropped from the distributions). Every kept item matches the source once whitespace is
normalised. The v0.5.1 description (a stray print statement and logger placement fixed in the filter
method, obsolete CCD contamination files removed, contamination data updated through 2026-02-22)
belonged to that release and is not carried over (rule 10).

**Version PID** (rule 17). https://doi.org/10.5281/zenodo.25340389 is the Zenodo deposit for exactly
this release: DataCite version `v0.6.0`, title `HinodeXRT/xrtpy: v0.6.0`,
`IsSupplementTo https://github.com/HinodeXRT/xrtpy/tree/v0.6.0`, `IsVersionOf 10.5281/zenodo.15177687`,
and listed in that concept's `HasVersion` relations. The concept DOI in Field 2 (13157913) is a
different, manually uploaded concept and is never written here.

**Stored vs. rendered — do not confuse them.** The view renders a stored version as
`XRTpy: A Hinode X-Ray Telescope Python Package - <number>`; that rendering is not the stored number and
must not be written back. An older stored value, `version 0.4.1`, came straight from the manual Zenodo
deposit's own `version` field and was replaced as malformed.

### 13. Programming Language (RECOMMENDED)
- **Value:** `Python 3.x`
- **Source:** Live HSSI; the earlier duplicate HSSI submission carried the identical value;
  `pyproject.toml` at `v0.6.0`: `requires-python = ">=3.11"` (`>=3.13` at `f3e6080f`) and `Programming Language :: Python :: 3 :: Only`.
- **Controlled-list spelling:** `Python 3.x`.
- **Supported Python versions (repo detail):** 3.11 through 3.15 at `v0.6.0`. Source: `pyproject.toml`
  `requires-python = ">=3.11"` and classifiers, plus the `.github/workflows/ci.yml` test matrix
  (3.15/Ubuntu, 3.14/Windows, 3.13/Ubuntu, 3.12/macOS with coverage, 3.11/Windows lowest direct
  dependencies). The 0.6.0 changelog records adding 3.14 and 3.15 and deprecates 3.11 and 3.12; the
  default branch at `f3e6080f` has dropped them for v0.7.0 (`requires-python = ">=3.13"`). All are
  covered by `Python 3.x`.
- **Secondary languages present in the repository (not controlled values):** two IDL `.pro` scripts
  under `IDL_scripts/IDL_test_scripts/` used solely to generate reference test data for validating
  XRTpy against SolarSoft, and BibTeX bibliography files. The 2025-10-09 canonical file listed "TeX"
  and "IDL" from SoMEF; neither is a user-facing language capability of the package, so neither is
  added as a controlled value.

### 14. Reference Publication (RECOMMENDED)
- **Value:** https://doi.org/10.21105/joss.06396
- **Citation:** Velasquez, J., Murphy, N., Reeves, K. K., Slavin, J., Weber, M., & Barnes, W.
  (2024). XRTpy: A Hinode-X-Ray Telescope Python Package. *Journal of Open Source Software*,
  9(100), 6396. https://doi.org/10.21105/joss.06396
- **Source:** Live HSSI; `docs/acknowledging_xrtpy.rst`; `docs/bibliography.bib` (`velasquez:2024`);
  README citation section. DOI resolves.

### 15. License (RECOMMENDED)
- **License:** BSD 2-Clause "Simplified" License
- **License URI:** https://spdx.org/licenses/BSD-2-Clause.html
- **Source:** Live HSSI; `LICENSE` file (BSD 2-Clause, "Copyright (c) 2021-2024, XRTpy
  contributors", unchanged at `v0.6.0`); `pyproject.toml` at `v0.6.0` `license = "BSD-2-Clause"`, an
  SPDX expression (PEP 639) that replaced the earlier classifier `License :: OSI Approved :: BSD
  License`; PyPI `license_expression` `BSD-2-Clause` for 0.6.0; DataCite `rightsIdentifier =
  bsd-2-clause` (SPDX) for deposit 13157914.
- **Controlled-list spelling:** `BSD 2-Clause "Simplified" License`, whose live `License` row
  carries `url = https://spdx.org/licenses/BSD-2-Clause.html`. This supersedes the 2025-10-09
  canonical file's `https://opensource.org/licenses/BSD-2-Clause`, which is not the URI the
  controlled list binds to.

---

## Section 2: Additional Data

### 16. Keywords (OPTIONAL)

**Values:**

- `heliophysics`
- `hinode spacecraft`
- `open source software`
- `python`
- `solar physics`
- `x ray telescope (xrt)`
- `data analysis`
- `solar`
- `solar imaging`
- `pyhc package`
- `hinode`
- `x-ray`
- `xrt`
- `differential emission measure`
- `emission measure`
- `temperature response`

- **Project-declared (rule 9).** Six derive from the subjects the project wrote on its Zenodo deposit
  13157914 (`Solar Physics`, `Hinode Spacecraft`, `Python`, `Heliophysics`, `open source software`,
  `X-Ray Telescope (XRT)`). `hinode`, `x-ray` and `xrt` are the `pyproject.toml` `keywords`
  (`["Hinode", "Solar Physics", "x-ray", "XRT"]`, unchanged from `0ef8e363` to `v0.6.0`). Rule 9 includes
  the project's own accurate keywords even where they overlap another value or field, so they are
  recorded although `hinode spacecraft`, `x ray telescope (xrt)` and Field 31 cover related ground.
  `hinode` binds the existing row; `x-ray` and `xrt` have no row in any case, separator or plural form
  and are minted lower-case (rule 12).
- **Superseded exclusion.** An earlier revision of this file declined `hinode`, `x-ray` and `xrt` as
  near-duplicates that would only add vocabulary noise. That reasoning is the rule-6 test for terms an
  extractor proposes; rule 9 governs project-declared terms and includes them.
- **Domain terms a searcher would type (rule 10), binding existing rows.** `differential emission
  measure` and `emission measure`: since v0.6.0 `XRTDEMIterative` infers the DEM from multi-filter
  intensities (`docs/dem_overview.rst`), and `temperature_from_filter_ratio` has long returned emission
  measure maps. `temperature response`: `TemperatureResponseFundamental` is a headline capability (JOSS
  Figure 2, `examples/temperature_response.py`).
- **`pyhc package` (rule 15).** XRTpy is listed in the PyHC registry's `_data/projects.yml`.
- **`data analysis` and `solar`** are corroborated by the PyHC registry entry's `keywords`
  (`solar`, `specific`, `data_analysis`, `hinode`); `specific` is the registry's scope tag and never a
  keyword (rule 2), and the token `data_analysis` binds the clean `data analysis` row.
- **`solar imaging`.** `docs/index.rst` frames the package around "the world of X-ray solar
  imaging", and XRT imaging is what every XRTpy product is derived from.
- **Considered and not added:** `instrument response` (Field 4 carries the capability as two
  `Instrument Response` values, rule 6); `image deconvolution` and `electron temperature` (each the
  capability of one routine in a larger package; the field already carries the package's broader
  diagnostics). `dem` has no row and the full term is recorded.
- **Normalization note:** keywords are stored lower-case and rendered Title Case (HSSI renders
  `X Ray Telescope (Xrt)`); compare stored names, never the rendering.

### 17. Data Sources (OPTIONAL)

**Values:**

- `Observatory/Mission-specific`
- `HTTP/HTTPS Directories`

- **`Observatory/Mission-specific`** (rule 8) — the CfA XRT archive is Hinode/XRT-specific:
  `xrtpy/util/filename2repo_path.py` resolves XRT filenames to their URLs under
  `https://xrt.cfa.harvard.edu/`, and `xrtpy/util/make_exposure_map.py` downloads them with
  `astropy.utils.data.download_file`. The observatory is cross-listed in Field 32 (`Hinode`).
- **`HTTP/HTTPS Directories`** (rule 9). `xrtpy.util.SSW_MIRRORS` =
  (`https://sohoftp.nascom.nasa.gov/solarsoft/`, `https://hesperia.gsfc.nasa.gov/ssw/`) are
  multi-mission SolarSoft HTTPS directory trees, from which `deconvolve` and `remove_lightleak` build
  paths and fetch the XRT PSF and light-leak calibration files through `sunpy.data.manager`. These
  files are SolarSoft's, not the package's own bundled material (rule 5).
- **`The Virtual Solar Observatory.` — removed (rules 2 and 4).** HSSI held it until the v0.6.0
  release update. XRTpy ships no VSO code at `v0.6.0`: VSO is reached only by the gallery examples
  (`examples/sorting_data.py`, `examples/deconvolving.py`,
  `examples/temperature_from_filter_ratios.py`), which call `sunpy.net.Fido.search(a.Instrument("xrt"))`.
  The examples are not part of the distribution, and Fido is sunpy's retrieval client, which needs the
  `sunpy[net]` extra that XRTpy does not depend on (`sunpy[map]>=5.1`; only the `docs` extra adds
  `net`). A wrapper does not claim the retrieval routines of the library it runs (rule 4). An earlier
  revision of this file kept the row because VSO is the documented route by which XRT data reaches
  XRTpy; the current rules count only sources the distribution itself reaches.
- **Corrected 2026-07-29:** the former value `Other - https://xrt.cfa.harvard.edu/level1/` no longer
  exists in the Data Sources vocabulary. Its meaning is represented by `Observatory/Mission-specific`,
  so it should not be re-proposed.

### 18. Input File Formats (RECOMMENDED)

**Values:**

- `FITS`
- `IDL.sav`

- **`FITS`** — live HSSI and the earlier duplicate HSSI submission agreed. XRT Level 1 / Level 2
  data are read as `sunpy.map.Map` (`XRTMap`) objects; `xrtpy/util/make_exposure_map.py` uses
  `astropy.io.fits` (`fits.getheader`, `fits.getval`, `fits.open`) directly; PSF and light-leak
  calibration files are FITS.
- **`IDL.sav`.** Reading SolarSoft IDL save-format files is a defining capability, since
  XRTpy's whole design goal is reproducing the IDL routines' numbers:
  `xrtpy/response/channel.py` reads `xrt_channels_v0017.genx` via
  `sunpy.io.special.genx.read_genx`; `xrtpy/response/effective_area.py` reads
  `xrt_contam_on_ccd.sav` and `xrt_contam_on_filter.geny` via `scipy.io.readsav`;
  `xrtpy/response/temperature_response.py` reads the three CHIANTI emission models
  (`XRT_emiss_model.default_CHIANTI*.geny`) via `scipy.io.readsav`. `scipy.io.readsav` is the IDL
  SAVE-file reader, and GENX is a SolarSoft IDL save format.
- **Controlled-list spellings:** `FITS`, `IDL.sav`.
- **`ascii` — considered and deliberately excluded.** `xrtpy/response/effective_area.py`
  (`n_DEHP_attributes`) reads the plain-text table `xrtpy/response/data/n_DEHP.txt` line by line,
  but that is a small bundled constants table, not a format users can supply data in. Field 18 is
  limited to formats actually supported for data input.

### 19. Output File Formats (RECOMMENDED)
- **Value:** `FITS`
- **Source / evidence:** `make_results_maps` in `xrtpy/response/temperature_from_filter_ratio.py`
  constructs complete FITS/WCS headers for every derived product — copying and repairing `NAXIS`,
  `NAXIS1/2`, `CRPIX1/2`, `CRVAL1/2`, `CDELT1/2`, `CUNIT1/2`, `CTYPE1/2`, `CROTA1/2`, `DSUN_OBS`,
  `RSUN_REF`, `RSUN_OBS`, `SOLAR_B0`, `HGLN_OBS`, `HGLT_OBS`, and setting `BUNIT`, `L1_file1`,
  `L1_file2`, `HISTORY` and `keycomments`. `deconvolve` and `remove_lightleak` likewise append to
  `HISTORY` and return `XRTMap` objects. Every public XRTpy product is therefore a
  FITS-header-complete `sunpy.map` object that serializes to FITS via `Map.save()`.
- **Caveat (stated honestly):** XRTpy itself never calls a file writer — no `writeto`, `Map.save`,
  `savetxt` or equivalent appears anywhere in `xrtpy/`. FITS is the format of the generated
  products, produced by the caller invoking `Map.save()`. No other output format has any support.
- **Controlled-list spelling:** `FITS`.

### 20. Operating System (RECOMMENDED)

**Values:**

- `Linux`
- `Mac`
- `Windows`
- `Operating System Independent`

- **Source** (rule 3): XRTpy is pure Python with no compiled extension, and `pyproject.toml` declares
  `Operating System :: OS Independent`, giving `Operating System Independent`. The specific rows are the
  OSes its CI runs on: at `v0.6.0`, `.github/workflows/ci.yml` runs jobs on `ubuntu-latest`,
  `macos-latest` (Python 3.12 with coverage) and `windows-latest` (Python 3.14, and Python 3.11 with the
  lowest direct dependencies). `docs/install.rst` also gives Windows install steps.
- **Watch item.** At the pin `f3e6080f` the macOS job left the CI matrix along with Python 3.12, ahead of
  v0.7.0; the matrix now runs only Ubuntu and Windows jobs. `Mac` rests on the v0.6.0 release's CI. If a
  later release is tested on no macOS runner and the project names no macOS support, `Mac` no longer
  passes rule 3.
- **Controlled-list correction:** the valid OS-agnostic value is `Operating System Independent`,
  not `OS Independent` as listed in the 2025-10-09 canonical file.
- **Controlled-list spellings:** `Linux`, `Mac`, `Windows`, `Operating System Independent`.

### 21. CPU Architecture (RECOMMENDED)
- **Value:** `CPU Independent`
- **Source / evidence:** XRTpy is pure Python with no compiled extensions — PyPI publishes only
  `xrtpy-0.6.0-py3-none-any.whl` (universal `py3-none-any` wheel) plus an sdist, and
  `pyproject.toml` (build backend `uv_build`) declares no build extensions. The v0.6.0 CI also ran on
  x86-64 Linux/Windows and Apple Silicon macOS runners.
- **Controlled-list spelling:** `CPU Independent`.
- **Deliberately not added:** `x86-64` and `Apple Silicon arm64`, although both are CI-verified —
  `CPU Independent` already asserts the stronger, accurate claim, and listing specific architectures
  alongside it is redundant.

### 22. Related Phenomena (OPTIONAL)

**Values:**

- `Coronal Heating`
- `Solar Corona`
- `Solar Flares`
- `X-ray emission`

- The stored set was already a strict superset of the set the earlier duplicate HSSI submission
  carried, which lacked `X-ray emission`.
- **Source / evidence:** `docs/about_xrt.rst` (XRT observes the corona at 1–10 MK);
  `docs/getting_started.rst` (coronal temperature and emission measure diagnostics);
  `joss/paper.md` ("diagnosing coronal temperatures from less than 1 MK to more than 10 MK");
  the bibliography's flare and X-ray references (`Guidoni:2015`, `Fludra:1999`). Since v0.6.0,
  `docs/dem_overview.rst` presents the DEM solver as a diagnostic for "coronal heating, solar flares, and
  the thermal structure of active regions", direct support for `Coronal Heating` and `Solar Flares`.
- **Considered and deliberately excluded:** `Coronal Mass Ejections`, `Geomagnetic Storms`, and
  `Solar Wind` are not XRTpy functionality. `Coronal Holes` is not an available value.

### 23. Development Status (RECOMMENDED)
- **Value:** `Active`
- **Source / evidence:** repostatus.org's `Active`: "The project has reached a stable, usable state and is
  being actively developed." XRTpy has stable releases on PyPI, most recently v0.6.0 (2026-12-17), a published
  JOSS paper, and continuing development: the default branch's latest commit (`f3e6080f`, 2026-12-17)
  prepares v0.7.0, and the repository is not archived.
- **Controlled-list spelling:** `Active`.
- **Note:** `pyproject.toml` carries the trove classifier `Development Status :: 4 - Beta`. That is a
  different taxonomy and does not map to repostatus `WIP`: "Initial development is in progress, but there
  has not yet been a stable, usable release suitable for the public." XRTpy has had stable public
  releases since v0.1.0.

### 24. Documentation (RECOMMENDED)
- **Value:** https://xrtpy.readthedocs.io
- **Source:** Live HSSI; `pyproject.toml` `urls.Documentation`; README; PyHC registry `docs`. URL resolves.
- **Additional documentation entry points (context, not additional field values):**
  - Installation guide — https://xrtpy.readthedocs.io/en/latest/install.html
  - Getting started — https://xrtpy.readthedocs.io/en/latest/getting_started.html
  - Example gallery — https://xrtpy.readthedocs.io/en/latest/generated/gallery/index.html
  - Changelog — https://xrtpy.readthedocs.io/en/stable/changelog/index.html
  - Contributing guide — https://xrtpy.readthedocs.io/en/latest/contributing.html

### 25. Funder (OPTIONAL)

**Funder 1:**
- **Organization:** National Aeronautics and Space Administration
- **Funder Identifier:** https://ror.org/027ka1x80
- **Source:** `README.md` Acknowledgements at `v0.6.0` (line 51) — "The development of XRTpy has been
  supported by NASA contract **NNM07AB07C** and NASA award **80NSSC26K0013** to the Smithsonian
  Astrophysical Observatory"; `joss/paper.md` Acknowledgements names the contract in the same terms.
  The statement is about the software's development, so it qualifies (rule 8). ROR `027ka1x80` display
  name is `National Aeronautics and Space Administration` (acronym `NASA`); the acronym is expanded.
  NASA made awards NNM07AB07C and 80NSSC26K0013 in Field 26 (rule 11).

**Funder 2:**
- **Organization:** U.S. National Science Foundation
- **Funder Identifier:** https://ror.org/021nxhr62
- **Source:** `joss/paper.md` Acknowledgements — "N.A.M. acknowledges support from NSF CSSI award
  1931388". NSF Award 1931388 is the PlasmaPy CSSI award ("Collaborative Research: Frameworks: An open
  source software ecosystem for plasma physics"; awardee Smithsonian Institution Astrophysical
  Observatory; 2019-10-01 to 2025-09-30), which supports N. A. Murphy, an XRTpy author (Author 2 in
  Field 6); see Field 26.
- **Settled: kept by curator decision (2026-12-18).** The statement is phrased as support for one author
  rather than for the software, which Field 25 rule 3 would exclude, and the README's own funding
  statement names NASA only. The HSSI curator declined removing NSF; the attribution rests on the
  acknowledgment in XRTpy's own reference publication, for one of its main developers (Author 2). Do not
  re-propose removing NSF on rule 3 alone; reopen only if a project source contradicts the attribution.
- **Naming note.** The ROR record's display name is `U.S. National Science Foundation`, which is the name
  recorded above. An earlier revision used `National Science Foundation`; the shared ROR shows that these
  names refer to the same entity.

### 26. Award Title (OPTIONAL)

**Award 1:**
- **Award Title:** Hinode X-Ray Telescope — **curatorial display label, not an official award title.
  See the note below.**
- **Award Number:** NNM07AB07C — **this is the authoritative datum for Award 1.**
- **Funder:** National Aeronautics and Space Administration
- **Source (award number):** `README.md` Acknowledgements; `joss/paper.md` Acknowledgements. NASA
  contract to the Smithsonian Astrophysical Observatory.
- **Source (award title):** none — the title is a curatorial display label, not extracted metadata.
- **Rationale:** the award number is supported by the README at `v0.6.0`. The title is a
  user-approved curatorial display label on an existing Award row, which keeps its stored name (rule 15).

> **The Award 1 title is a curatorial display label, not extracted metadata.**
>
> - **No official NASA award title exists for `NNM07AB07C`.** Verified by web search; the number
>   appears throughout the literature only as a bare contract number.
> - **The contract is broader than XRTpy, and broader than Hinode/XRT.** NASA NTRS shows
>   `NNM07AB07C` also funding Marshall Grazing Incidence X-Ray Spectrometer (MaGIXS) sounding-rocket
>   work at the Smithsonian Astrophysical Observatory
>   (https://ntrs.nasa.gov/citations/20230017937). It is a broad NASA/MSFC–SAO contract. The label
>   therefore names **the mission this software serves**; it must not be read as describing the
>   contract's scope, and it is not a citation.
> - **Why a label exists at all.** HSSI cannot store an award without a title. Without a label this
>   award could not be recorded at all.
> - **Precedent.** HSSI already labels title-less awards by the mission served rather than by the
>   contract's legal scope — `MMS` / `NNG04EB99C` and `THEMIS` / `NAS5-02099`. The award name serves
>   as a display label; the award number is the authoritative value.

**Award 2:**
- **Award Title:** Collaborative Research: Frameworks: An open source software ecosystem for plasma physics
- **Award Number:** 1931388
- **Funder:** U.S. National Science Foundation
- **Source:** `joss/paper.md` Acknowledgements gives the award number; the title is the NSF award record
  for ID 1931388 (Directorate for Computer & Information Science & Engineering / Office of Advanced
  Cyberinfrastructure; awardee "Smithsonian Institution Astrophysical Observatory"; 2019-10-01 to
  2025-09-30), the PlasmaPy CSSI award that supports N. A. Murphy. An existing Award row carries it.
- **Identification note:** three sibling awards share this title under different numbers
  (1931393 / 1931429 / 1931435), so the number, not the title, identifies it.
- **Settled: kept by curator decision (2026-12-18),** together with its funder in Field 25: the HSSI
  curator declined removing it, and it rests on the same acknowledgment in XRTpy's reference publication.
  Do not re-propose its removal under Field 26 rule 3 alone.

**Award 3:**
- **Award Title:** National Aeronautics and Space Administration grant — **a descriptive label
  (rule 9), not the official title.**
- **Award Number:** 80NSSC26K0013
- **Funder:** National Aeronautics and Space Administration (https://ror.org/027ka1x80)
- **Source:** `README.md` Acknowledgements at `v0.6.0` (line 51; added by the squash commit `8c36335`,
  "Make minor documentation updates (#413)", whose body lists "Add grant number"): "NASA award **80NSSC26K0013** to the Smithsonian Astrophysical Observatory". USAspending
  confirms it: a NASA project grant to the Smithsonian Institution, 2025-08-28 to 2027-08-25 (CFDA 43.001);
  a query for a nonsense number in the same series returns nothing.
- **Why a descriptive label.** USAspending's description for this award is the generic NASA Science
  Mission Directorate text ("EXECUTE A BALANCED SCIENCE PROGRAM BASED ON DISCIPLINE-SPECIFIC GUIDANCE
  FROM THE NATIONAL ACADEMIES …"), which describes the directorate's programme, not this award, and the
  README gives the award no name of its own. The label follows rule 9's `<funder full name> grant` form,
  as other NASA awards in HSSI are labelled. No Award row carried this number before the v0.6.0 release
  update.
- **Probable but unproven match.** ADS proposal record `2024htm..prop...15V`, "Modernizing XRTpy:
  Integrating Python-Based DEM Analysis for Hinode/XRT Observations" (NASA proposal 24-HTM24-0015,
  J. Velasquez, SAO), fits the award's recipient and dates, but no document ties that proposal to
  80NSSC26K0013. Its title is not used; adopt it only if a source links the two. Changing the stored
  label later is a rename of a shared Award row, which goes through the database workflow.

**Per-award funder attribution.** NASA made NNM07AB07C and 80NSSC26K0013, as the README states; NSF made
1931388, as the JOSS acknowledgment and the NSF award record state.

---

## Section 3: Additional Metadata

### 27. Related Publications (OPTIONAL)

These are the instrument, mission, calibration, atomic-physics and DEM-method papers that XRTpy
implements or cites as the basis of its computations (rule 4), followed by papers that use XRTpy for
their results (rule 5). The Field 14 reference publication (the JOSS paper) is not repeated here. Every
DOI below resolves to the stated article via Crossref; the two papers without a DOI are recorded by their
ADS abstract pages.

**Basis of the software (rule 4).**

1. **Golub, L. et al. (2007).** The X-Ray Telescope (XRT) for the Hinode Mission. *Solar Physics*,
   243(1), 63–86. https://doi.org/10.1007/s11207-007-0182-1
   *Evidence:* the XRT instrument paper; cited in `docs/index.rst` (`golub:2007`) and `joss/paper.md`.
2. **Kosugi, T. et al. (2007).** The Hinode (Solar-B) Mission: An Overview. *Solar Physics*, 243(1),
   3–17. https://doi.org/10.1007/s11207-007-9014-6
   *Evidence:* the Hinode mission paper; cited in `docs/index.rst` (`kosugi:2007`) and `joss/paper.md`.
3. **Narukage, N. et al. (2011).** Coronal-Temperature-Diagnostic Capability of the Hinode/X-Ray
   Telescope Based on Self-Consistent Calibration. *Solar Physics*, 269(1), 169–236. https://doi.org/10.1007/s11207-010-9685-2
   *Evidence:* the emission model behind XRTpy's temperature response; cited in
   `docs/getting_started.rst` (`narukage:2011`) and `joss/paper.md`.
4. **Narukage, N. et al. (2014).** Coronal-Temperature-Diagnostic Capability of the Hinode/X-Ray
   Telescope Based on Self-consistent Calibration. II. Calibration with On-Orbit Data. *Solar Physics*,
   289(3), 1029–1042.
   https://doi.org/10.1007/s11207-013-0368-7
   *Evidence:* cited in `docs/getting_started.rst` (`narukage:2014`) and `joss/paper.md`.
5. **Takeda, A., Yoshimura, K., & Saar, S. H. (2016).** The Hinode/XRT Full-Sun Image Corrections
   and the Improved Synoptic Composite Image Archive. *Solar Physics*, 291, 317–333.
   https://doi.org/10.1007/s11207-015-0823-8
   *Evidence:* cited directly in the code — the `xrtpy/image_correction/remove_lightleak.py`
   docstring cites `Takeda:2016`, p. 317 as the basis of the light-leak correction.
6. **Feldman, U. (1992).** Elemental abundances in the upper solar atmosphere. *Physica Scripta*,
   46(3), 202–220. https://doi.org/10.1088/0031-8949/46/3/002
   *Evidence:* XRTpy's default CHIANTI **coronal** abundance model; cited in
   `docs/getting_started.rst` (`feldman:1992`).
7. **Grevesse, N., Asplund, M., & Sauval, A. J. (2007).** The Solar Chemical Composition.
   *Space Science Reviews*, 130(1–4), 105–114. https://doi.org/10.1007/s11214-007-9173-7
   *Evidence:* basis of XRTpy's `"photospheric"` abundance option; cited in
   `docs/getting_started.rst` (`Grevesse:2007`).
8. **Fludra, A. & Schmelz, J. T. (1999).** The absolute coronal abundances of sulfur, calcium, and
   iron from Yohkoh-BCS flare spectra. *Astronomy and Astrophysics*, 348, 286–294.
   https://ui.adsabs.harvard.edu/abs/1999A&A...348..286F/abstract
   *Evidence:* basis of XRTpy's `"hybrid"` abundance option (`docs/getting_started.rst:65`,
   `Fludra:1999`). It has no DOI, so the entry is its ADS abstract page.
9. **Dere, K. P. et al. (1997).** CHIANTI — an atomic database for emission lines.
   *Astronomy and Astrophysics Supplement Series*, 125, 149–173. https://doi.org/10.1051/aas:1997368
   *Evidence:* the atomic database underpinning every temperature response computation
   (`xrtpy/response/data/chianti_emission_models/`); `joss/paper.md`: "The CHIANTI database is
   described in [@Dere:1997]".
10. **Del Zanna, G., Dere, K. P., Young, P. R., & Landi, E. (2021).** CHIANTI—An Atomic Database for
    Emission Lines. XVI. Version 10, Further Extensions. *The Astrophysical Journal*, 909, 38.
    https://doi.org/10.3847/1538-4357/abd8ce
    *Evidence:* the CHIANTI version XRTpy's emission models are computed with; `joss/paper.md`: "the
    version used in XRTpy is CHIANTI version 10.0 [@DelZanna:2020]".
11. **Weber, M. A., DeLuca, E. E., Golub, L., & Sette, A. L. (2004).** Temperature diagnostics with
    multichannel imaging telescopes. *Proceedings of the International Astronomical Union*, 2004
    (IAU Symposium 223), 321–328. https://doi.org/10.1017/s1743921304006088
    *Evidence:* the method behind the XRT iterative DEM solver that `XRTDEMIterative` ports (v0.6.0);
    one of the two references of `docs/dem_overview.rst` (`weber:2004`).
12. **Golub, L., DeLuca, E. E., Sette, A., & Weber, M. (2004).** Differential Emission Measure
    Reconstruction with the SolarB X-Ray Telescope. In *The Solar-B Mission and the Forefront of Solar
    Physics*, ASP Conference Series 325, 217–222.
    https://ui.adsabs.harvard.edu/abs/2004ASPC..325..217G/abstract
    *Evidence:* the other reference of `docs/dem_overview.rst` (`golub:2004`), on DEM reconstruction with
    XRT's filters. It has no DOI. The repository's `docs/bibliography.bib` titles it "DEM analysis with
    the X-Ray Telescope (XRT) for Solar-B"; the title above is the ADS record's.

**Uses of the software (rule 5).** Each states deliberately what it used XRTpy for:

13. **Xie, X., Reeves, K. K., Shen, C., et al. (2025).** Supra-arcade Downflows in an Extensive Fan
    Associated with a Giant Quiescent Solar Filament Eruption. *The Astrophysical Journal*, 993, 26.
    https://doi.org/10.3847/1538-4357/ae0715 — XRT images deconvolved with `deconvolve` and
    temperatures derived with `temperature_from_filter_ratio`; the acknowledgements thank the XRTpy
    developers.
14. **Xie, X., Chen, A., Suarez, C., Reeves, K. K., et al. (2025).** Disentangling Thermal and
    Abundance Characteristics in a Solar Flare Using SDO/AIA, Hinode/XRT, and MinXSS-1 Observations.
    *The Astrophysical Journal*, 995, 117. https://doi.org/10.3847/1538-4357/ae1615 — XRT effective areas from
    `EffectiveAreaFundamental.effective_area()` for a DEM analysis.
15. **Joseph, W. M., Stelzer, B., Orlando, S., & Klawin, M. (2026).** The Sun as an X-ray star: V. A new
    method to retrieve coronal filling factors. *Astronomy & Astrophysics*, 708, A151.
    https://doi.org/10.1051/0004-6361/202557814 — XRT images corrected with `remove_lightleak` (XRTpy
    v0.5.0).
16. **Cranmer, S. R., & Gilly, C. R. (2026).** Testing Theories of Solar Coronal Heating with
    Three-dimensional Forward Modeling. *The Astrophysical Journal*, 1008, 49.
    https://doi.org/10.3847/1538-4357/ae8f30 — XRTpy v0.5.0 response functions and deconvolution.
17. **Sand, M. O., Rouppe van der Voort, L., Bose, S., Nóbrega-Siverio, D., et al. (2026).** Evidence
    for plasmoid formation related to a hot UV burst in the solar atmosphere. *Astronomy &
    Astrophysics*, 714, A509. https://doi.org/10.1051/0004-6361/202660799 — "We used the SunPy (The
    SunPy Community et al. 2020) and XRTPy (Velasquez et al. 2024) packages for the corresponding data
    analysis."

**The list as a whole (rule 4).** The basis papers each stand behind a distinct capability: the
instrument and mission (1–2), the temperature-diagnostic method (3–4), the light-leak correction (5),
the three abundance options (6–8), the atomic database and its version (9–10), and the DEM solver added in
v0.6.0 (11–12). They are the references the docs and the JOSS paper give for those capabilities, so the
list explains the software rather than burying it. XRTpy's citing literature is still small, so each use
shows a searcher where it is applied (rule 5).

**Search recorded (2026-12-18).** ADS full-text search for "XRTpy" (body and acknowledgements), and ADS citations of
the JOSS DOI and of the Zenodo DOIs, with a nonsense-term control returning nothing. Besides the five uses above, the hits were the JOSS paper itself
(Field 14) and three ineligible records (rule 1): the AGU meeting abstracts `2022AGUFMSH42E2330V` and
`2023AGUFMSH11F2679C`, and the NASA proposal record `2024htm..prop...15V` (see Field 26). The Zenodo DOIs
had no citing papers.

**Earlier exclusions superseded.** An earlier revision of this file excluded Fludra & Schmelz (1999)
and Del Zanna et al. (2021) because no DOI for them appears in the repository's sources. The current
rule records a paper by its DOI wherever resolved, or by its ADS page when it has none.

**Data-quality finding (repository bug, not propagated):** `docs/bibliography.bib` at `v0.6.0` still
gives `Guidoni:2015` the DOI `10.1007/s11214-007-9173-7`, which belongs to `Grevesse:2007`;
`joss/paper.bib` has the correct value `10.1088/0004-637X/800/1/54`. Guidoni et al. (2015) is only the
source of the example dataset in JOSS Figure 3, so it is not proposed for Field 27.

### 28. Related Datasets (OPTIONAL)

**No DOI exists for Hinode/XRT data
products** — neither the CfA XRT archive, DARTS, nor SPASE publishes a dataset DOI for XRT Level 1
or Level 2 Synoptics. The form explicitly permits an APA citation with a permanent link in that
case, so both entries below are asserted in citation-with-link form. They identify the exact archive
products XRTpy is built to read.

1. Smithsonian Astrophysical Observatory. *Hinode/X-Ray Telescope (XRT) Level 1 Data* [Data set].
   https://xrt.cfa.harvard.edu/level1/
   *Evidence:* `xrtpy/util/filename2repo_path.py` resolves `L1_XRT*.fits` and `L1_XRT*.qual.fits`
   filenames to `level1/` and `data_products/Level1_Qual/` on this archive;
   `temperature_from_filter_ratio` is documented throughout as operating on "XRT level 1 data
   image" maps; `docs/getting_started.rst` "Data Products" names Level 1 data explicitly.
2. Smithsonian Astrophysical Observatory. *Hinode/X-Ray Telescope (XRT) Level 2 Synoptic Composite
   Images* [Data set]. https://xrt.cfa.harvard.edu/data_products/Level2_Synoptics/
   *Evidence:* `filename2repo_path` resolves `comp_XRT*` composites to
   `data_products/Level2_Synoptics/` and grade maps to `data_products/Level2_gmap/`;
   `remove_lightleak` operates specifically on "XRT synoptic composite images";
   `make_exposure_map` builds exposure maps from composite image headers
   (`SRTFNAME`/`MEDFNAME`/`LNGFNAME`); `docs/getting_started.rst` "Data Products" names Level 2
   Synoptics explicitly.

- **Note:** both entries use citation-with-permanent-link form because no DOI is available for XRT
  data — not because a DOI was overlooked.
- **Level 0 dataset — considered and excluded.** DataCite and SPASE hold one Hinode/XRT dataset with
  a DOI, https://doi.org/10.48322/fgsq-9f10, "Hinode XRT Level0 FITS"
  (`spase://NASA/NumericalData/Hinode/XRT/Level0/FITS`). XRTpy reads Level 1 and Level 2 products, not
  Level 0, so it is not a dataset XRTpy is built for. No DOI exists for the Level 1 or Level 2 Synoptics
  products recorded above, which is why they remain in citation-with-permanent-link form.
- **CHIANTI atomic database v10.0 — considered and deliberately excluded**
  (https://www.chiantidatabase.org/). XRTpy ships it as derived `.geny` emission-model files, but it
  is reference data consumed internally rather than a dataset users analyze *with* XRTpy, and it is
  already represented by the two CHIANTI publications in Field 27 (Dere et al. 1997; Del Zanna et
  al. 2021).

### 29. Related Software (OPTIONAL)

**Values:**

- sunpy — https://github.com/sunpy/sunpy
- SolarSoft — https://www.lmsal.com/solarsoft/

- **sunpy — https://github.com/sunpy/sunpy**
  - **URL form (rules 11 and 13).** sunpy is in the HSSI catalogue, and its entry's stored
    `code_repository_url` is `https://github.com/sunpy/sunpy`, copied byte for byte. The concept DOI
    https://doi.org/10.5281/zenodo.591887 was passed over: the site renders the raw URL as the link text,
    and a repository URL is legible where a DOI is not. HSSI held the concept DOI until the v0.6.0
    release update.
  - **Relevance:** passes the Field 29 gate as the **domain-specific framework XRTpy is built on**,
    not as a generic dependency. `pyproject.toml` requires `sunpy[map]>=5.1` at `v0.6.0` (`>=6.1` at `f3e6080f`); XRTpy's public
    API is expressed in sunpy types (`sunpy.map.sources.hinode.XRTMap`), and it uses
    `sunpy.io.special.genx`, `sunpy.data.manager`, `sunpy.image.resample`,
    `sunpy.image.transform`, `sunpy.time` and `sunpy.coordinates.sun`. `joss/paper.md`: "building on
    the SunPy framework [@SunPy:2020], XRTpy effectively utilizes the `Map` object for handling Hinode/XRT image
    data."

- **SolarSoft (the SolarSoft XRT IDL analysis routines) — https://www.lmsal.com/solarsoft/**
  - **URL form (rule 11).** SolarSoft is in the HSSI catalogue, and its entry's stored
    `code_repository_url` is exactly `https://www.lmsal.com/solarsoft/`. SolarSoft has no DOI and no
    browsable public git repository (it is distributed by rsync and from the project website).
  - **Relevance:** SolarSoft is XRTpy's direct **predecessor**, and replacing it is the package's
    stated reason for existing. The description says XRTpy "is designed to replace and modernize
    legacy IDL routines"; `joss/paper.md` says XRTpy "has been carefully written to ensure the
    consistency and replication of results obtained from the official IDL routines as described in
    the SolarSoft XRT Analysis Guide". The coupling is concrete: XRTpy downloads SSW calibration
    products (`PSF560.fits`, `PSF1000.fits`, the `term_p*.fits` light-leak images) from the SolarSoft
    mirrors in `xrtpy.util.SSW_MIRRORS`, reads SolarSoft GENX/`.geny` instrument files, and
    `IDL_scripts/IDL_test_scripts/*.pro` generate the IDL reference outputs its test suite validates
    against. Since v0.6.0, `XRTDEMIterative` is a port of SolarSoft's `xrt_dem_iterative2.pro`
    (`xrtpy/xrt_dem_iterative/dem_solver.py` docstring; `docs/changelog/0.6.0.rst`).
  - **Supporting evidence link:** the SolarSoft XRT Analysis Guide,
    https://xrt.cfa.harvard.edu/resources/documents/XAG/XAG.pdf — the instrument/software guide
    whose results XRTpy reproduces. Recorded as evidence, not as a second Field 29 value (it is a
    document, not software).

**Excluded under the relevance gate (audit trail).** The 2025-10-09 canonical file listed the raw
dependency block here; those entries are dropped:
- **Tier A, always excluded:** `numpy`, `scipy`, `matplotlib`, `scikit-image`, the build backend
  (`uv_build`; formerly `setuptools`, `setuptools-scm`, `wheel`), `pytest` and its plugins, `nox`,
  `sphinx` and its extensions. These are generic scientific-Python and tooling infrastructure, and
  being a dependency is not a relationship worth recording.
- **`astropy` (Tier B) — excluded.** Pervasively used (units, constants, `astropy.io.fits`,
  `astropy.time`, `astropy.utils.data`) but as internal infrastructure; there is no documented
  XRTpy↔astropy *exchange* beyond returning `Quantity`-typed values, which is true of most of the
  astronomy stack.
- **`lmfit` — excluded as generic infrastructure** (Field 30 rule 2). Since v0.6.0 it is
  imported by `xrtpy/xrt_dem_iterative/dem_solver.py` (`from lmfit import Parameters, minimize`) as the
  DEM solver's least-squares engine: a general curve-fitting library, equally at home outside
  heliophysics. An earlier revision of this file excluded it as a stale dependency imported nowhere,
  which was true before v0.6.0.

### 30. Interoperable Software (OPTIONAL)

**Values:**

- sunpy — https://github.com/sunpy/sunpy
- synthesizAR — https://github.com/wtbarnes/synthesizAR
- EMToolKit — https://github.com/jeplowman/EMToolKit
- hinode — https://github.com/sun-data/hinode

1. **sunpy — https://github.com/sunpy/sunpy** (in-catalogue `code_repository_url`; the concept DOI
   https://doi.org/10.5281/zenodo.591887 was passed over because the site renders the raw URL, and HSSI
   held that DOI until the v0.6.0 release update). Also documented under Field 29. sunpy meets rule 7 in
   the strongest form: XRTpy's public API both **accepts and returns** sunpy's data model.
   `temperature_from_filter_ratio(map1, map2)` takes `~sunpy.map.sources.hinode.XRTMap` inputs and
   returns a namedtuple of four `XRTMap` objects; `deconvolve(image_map)` and `remove_lightleak(in_map)`
   take and return `XRTMap`; `make_results_maps` constructs sunpy `Map` objects with full WCS headers.
   This is the worked example "sunpy ↔ ndcube (shared NDCube data model)". It is listed in **both**
   Field 29 (the framework XRTpy is built on) and here (a demonstrated exchange); each ground is
   independently evidenced (rule 9).
2. **synthesizAR — https://github.com/wtbarnes/synthesizAR** (rule 7, exchange seen from the other side).
   At `9b7f18f1`, `synthesizAR/instruments/hinode.py` imports `xrtpy`, and its `InstrumentHinodeXRT`
   builds each XRT channel from `xrtpy.response.TemperatureResponseFundamental(...)` (`CHIANTI_temperature`
   and `temperature_response()`) and XRTpy's filter-wheel mappings in `xrtpy.response.effective_area`,
   to forward-model XRT images from hydrodynamic loop simulations. No Zenodo deposit or HSSI entry
   exists; the URL is the upstream repository root (rule 11).
3. **EMToolKit — https://github.com/jeplowman/EMToolKit** (rule 7, other side). At `5130358d`,
   `EMToolKit/instruments/xrt.py` imports `xrtpy`, and `xrt_temperature_response` takes its XRT
   temperature responses from `xrtpy.response.TemperatureResponseFundamental` for EMToolKit's DEM
   computations; the README lists `xrtpy` among the required packages. Its concept DOI
   https://doi.org/10.5281/zenodo.6604712 was passed over for the repository root, because the site
   renders the raw URL.
4. **hinode — https://github.com/sun-data/hinode** (rule 7, other side). At `35167aa8`, the package
   (PyPI `hinode`) depends on `xrtpy~=0.5.1` (`pyproject.toml`), and `hinode/xrt/_response.py` computes
   XRT responses by calling `xrtpy.response.TemperatureResponseFundamental`, translating XRT filter names
   to XRTpy's (`_name_xrtpy`). No DOI or HSSI entry exists.

**Removed — EISPAC, aiapy and irispy** (rules 7 and 12; Field 29 rule 7). HSSI held them, as the
concept DOIs https://doi.org/10.5281/zenodo.7949515 (EISPAC), https://doi.org/10.5281/zenodo.10064346
(aiapy) and https://doi.org/10.5281/zenodo.10443678 (irispy), until the v0.6.0 release update. Their only
support is `joss/paper.md`: "interoperability with other packages is a work in progress that we've
started with the developers of aiapy…, EISpack…, and irispy-lmsal". That is a statement of intent, not a
shipped exchange: at `v0.6.0` XRTpy has no function, example, test or doc page that exchanges data with
any of them, and none of their repositories (`LM-SAL/aiapy`, `USNavalResearchLaboratory/eispac`,
`LM-SAL/irispy`) references XRTpy. Planned work is not a relation. Re-add any of them when a doc page,
example, converter or test on either side performs the exchange; their URLs would then be the
catalogue's `https://github.com/LM-SAL/aiapy` and `https://github.com/LM-SAL/irispy`, and EISPAC's
upstream root `https://github.com/USNavalResearchLaboratory/eispac`. An earlier revision of this file
listed them on the strength of the named collaboration, noting that sunpy was the only exchange
demonstrated in XRTpy's code.

**Considered and not added.** `sunkit-instruments` lists XRTpy among instrument packages in its
`docs/index.rst` (and its HSSI entry lists XRTpy as related software): a link in a list, not an exchange
(rule 5). `demreg`'s `python/README.md` suggests installing xrtpy "if working with that data and want the
latest temperature response functions", but ships no code, example or doc page that performs that
handoff (rule 7 not met). Research scripts and notebooks in personal repositories that import xrtpy
(profiling scripts, analysis pipelines, planning notebooks) are not published software a searcher could
use. Same Tier A / Tier B exclusions as Field 29 apply: numpy, scipy, matplotlib, scikit-image, lmfit and
astropy are not listed. PyHC membership (rule 3: ecosystem membership is not a demonstrated
interoperation with any particular package) is not used as a justification anywhere above.

### 31. Related Instruments (OPTIONAL)

- **Instrument Name:** `X-Ray Telescope`
- **Instrument Identifier:** `https://spase-metadata.org/SMWG/Instrument/Hinode/XRT`
- **Relevance gate:** passes decisively. XRTpy is purpose-built by the XRT instrument team to read,
  calibrate, model and analyze Hinode/XRT data specifically — instrument name in the software title,
  XRT channel/filter/CCD models, XRT effective area and temperature response, XRT PSF deconvolution,
  XRT light-leak correction, XRT archive path resolution.
- **SPASE resolution:** exactly **one** vocabulary entry represents this SPASE
  resource — name `X-Ray Telescope`, identifier `https://spase-metadata.org/SMWG/Instrument/Hinode/XRT`.
  The canonical label is the bare `X-Ray Telescope`, never `X-Ray Telescope (XRT)`.
- **Bare identifier adopted; the earlier decision declining it is superseded.** The vocabulary once
  held **three** distinct entries for this one SPASE resource — `X-Ray Telescope` under the bare
  identifier, and both `Hinode X-ray Telescope` (formerly stored on this entry) and
  `X-Ray Telescope (XRT)` under `.../SMWG/Instrument/Hinode/XRT.html`. Because HSSI distinguishes
  instruments by identifier alone, that duplicated `.html` identifier did not determine which of its
  two labels an entry resolved to. HSSI's instrument/observatory vocabulary has since been
  consolidated onto the identifiers registered in the maintained upstream vocabulary
  (api.heliophysics.net), in which **no `.html` identifier exists at all**: the `.html` forms were
  copy-paste artifacts of SPASE landing-page URLs created by the submission path, and the bare
  identifier is the maintained form. Exactly one row per canonical identifier now exists, so both the
  duplication and the label ambiguity are gone, and the labels `Hinode X-ray Telescope` and
  `X-Ray Telescope (XRT)` no longer exist as separate entries. An earlier revision of this file
  declined bare normalization on the premise that HSSI showed no convention favouring bare over
  `.html` and that many entries deliberately use `.html`; that decision was taken without comparing
  HSSI's vocabulary against the maintained upstream one, and the comparison falsifies its premise.
  The bare identifier recorded above is the correct value, and
  `https://spase-metadata.org/SMWG/Instrument/Hinode/XRT.html` should not be re-proposed.
- **Correction vs. the 2025-10-09 canonical file:** that file recorded
  `Instrument Name: X-Ray Telescope (XRT)` with `Instrument Identifier: Not found`. Both are
  superseded — the identifier exists, and the bare name `X-Ray Telescope (XRT)` would resolve to the
  *other* vocabulary entry, not this one's.
- **Considered and excluded under the relevance gate** (`Note:` for the audit trail):
  - `Hinode/EIS` (`.../SMWG/Instrument/Hinode/EIS`) and `Hinode/SOT`
    (`.../SMWG/Instrument/Hinode/SOT`) — named in `docs/about_xrt.rst` only as Hinode's other two
    instruments, and EIS appears only in the JOSS paper's planned interoperability with EISPAC. XRTpy
    reads neither instrument's data.
  - `SDO/AIA` and `IRIS` — named only through the JOSS paper's planned interoperability with aiapy and
    irispy (see Field 30). XRTpy reads neither instrument's data.
  - `Yohkoh/SXT` (`.../SMWG/Instrument/Yohkoh/SXT`) and `Yohkoh/HXT` — Yohkoh appears only as the
    heritage comparison in the SPASE Hinode description and, indirectly, as the source of the
    Yohkoh-BCS spectra behind the `Fludra:1999` hybrid abundance model. XRTpy does not support
    Yohkoh data.
  - FITS and the IDL GENX/`.sav` formats → Fields 18/19, not here (they are multi-instrument or
    generic formats).

### 32. Related Observatories (OPTIONAL)

- **Observatory Name:** `Hinode`
- **Observatory Identifier:** `https://spase-metadata.org/SMWG/Observatory/Hinode`
- **Source:** Earlier HSSI metadata for this software, confirmed against SPASE.
- **SPASE resolution:** exactly **one** matching vocabulary entry, name
  `Hinode`, identifier `https://spase-metadata.org/SMWG/Observatory/Hinode`. There is **no `.html`
  twin** and no same-name duplicate, unlike Field 31's since-resolved pre-consolidation state. The
  SPASE record itself confirms `ResourceID = spase://SMWG/Observatory/Hinode`,
  `ResourceName = Hinode`.
- **Relevance gate:** passes. XRTpy works exclusively with Hinode mission data products, reads the
  mission's own CfA archive (Field 17/28), and implements Hinode/XRT data conventions. Cross-listed
  with `Observatory/Mission-specific` in Field 17 as Field 17 instructs.
- **Considered and excluded** (`Note:` for the audit trail): `Solar Dynamics Observatory`, `IRIS`
  and `Yohkoh` — all present in the controlled list, all excluded because they appear only as
  interoperability or heritage context, never as data XRTpy reads.

### 33. Logo (OPTIONAL)
- **Value:** https://raw.githubusercontent.com/HinodeXRT/xrtpy/b60be80e42708ed655cceb2b86609da3e066f83a/docs/_static/images/XRTpy_logo.png
- **Source:** Live HSSI; `README.md` header image (`docs/_static/images/XRTpy_logo.png`);
  `docs/index.rst`; also configured as the gallery `default_thumb_file` in `docs/conf.py`, which
  usefully shows that upstream itself reaches this asset through a `raw.githubusercontent.com` URL
  rather than a repository-relative path — though upstream's form references the default branch.
  Verified to serve `image/png`. The value here pins the commit above instead, so no upstream rename,
  move or deletion can silently break it; at 125 characters it is well inside the 200-character limit.
- **Provenance correction:** the 2025-10-09 canonical file claimed the logo was "Listed in PyHC
  registry as well". The PyHC community-registry entry for XRTpy has **no `logo` field**; the URL
  comes from the repository, not PyHC.

---

## Supporting Context

### PyHC registry status
XRTpy is a **PyHC community package**, found in `_data/projects.yml` (not core, not unevaluated; read at
registry commit `7267a69c`). Registry entry: name `XRTpy`; description "A Python package for analyzing
data from the X-Ray Telescope instrument onboard the Hinode spacecraft."; docs
`https://xrtpy.readthedocs.io`; code `https://github.com/HinodeXRT/xrtpy`; contact Joy Velasquez;
keywords `solar`, `specific`, `data_analysis`, `hinode`; an `hssi:` link to the HSSI entry. Quality
ratings: community, documentation, testing and software maturity "Partially met"; Python 3 and license
"Good". `joss/paper.md` also thanks "the Python in Heliophysics Community at large". Since v0.6.0 the
repository runs the PyHC compliance and environment checks in CI (`.github/workflows/pyhc-actions.yml`).

### Contact points
- General contact: XRTpy@cfa.harvard.edu (README)
- Issue tracker: https://github.com/HinodeXRT/xrtpy/issues
- Primary contact / PyHC registry contact: Joy Velasquez

### Release history (context for Fields 10 and 12)
First public release v0.1.0 (2022-09-26, with v0.1.0b1 the same day); v0.4.0 (2023-12-05); v0.4.1
(2024-07-31, the JOSS submission release, deposited manually on Zenodo as 13157914); v0.5.0 (2025-04-08,
the first release deposited by the GitHub–Zenodo integration, concept 15177687); v0.5.1 (2026-04-22);
v0.5.2-pre (2026-07-22, pre-release); v0.6.0 (2026-12-17, the first release with DEM analysis). After
v0.6.0 the default branch is versioned 0.7.0.dev0, and its unreleased `docs/changelog/0.7.0.rst` (at
`f3e6080f`) records dropping Python 3.11 and 3.12.
