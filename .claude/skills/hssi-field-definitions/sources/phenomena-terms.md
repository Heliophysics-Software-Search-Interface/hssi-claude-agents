# Related Phenomena — rough descriptions of the terms

> **Read this first. These are not scientific definitions.** They are rough, plain-language working
> notes, written only to help the HSSI metadata agent recognise which phenomenon a piece of software
> works on. They are deliberately short, they leave out nuance and exceptions, and specialists may
> describe these phenomena differently. They make no claim about the science.
>
> **The Helio-KNOW ontology is the master.** The terms, their exact names and how they group come from
> [`hk_phenomenon.ttl`](https://github.com/rmcgranaghan/Helio-KNOW/blob/main/data-models/hk_phenomenon.ttl).
> Where the ontology gives a term a definition (`skos:definition`), that definition takes precedence over
> the description here. When the ontology changes, it wins and this file is updated to match.

## How this file is used

- The rules for choosing phenomena are in `fields/22-related-phenomena.md`. This file only helps the agent
  match what a piece of software does to the right term.
- A description here is never evidence by itself. A term is chosen only when the software's own code or
  sources support it (Field 22, rule 5).
- *Code that earns it* lists typical signs worth checking. It is neither complete nor required.
- The groups a term belongs to are shown in brackets, as the ontology's tree gives them; the groups
  table itself is in the Field 22 guide (rule 8).
- These descriptions are for the agent, not for the website. Do not load them into HSSI's `definition`
  (tooltip) field; the ontology's own definitions belong there once they exist.

### Sun and solar radiation

| Term (group) | Rough description | Code that earns it |
|---|---|---|
| Burst | Sudden eruptive release of solar energy; the group for flares and CMEs | Code that treats eruptions as a class (event lists covering both); otherwise pick the member |
| Flare (Burst) | Sudden brightening across the spectrum as magnetic energy is released in the solar atmosphere | Flare detection or catalogues, GOES flare-class conversion, flare forecasting, flare spectral fitting |
| Coronal Mass Ejection (Burst) | Eruption of magnetised plasma from the corona into the heliosphere | CME detection in coronagraph images, geometric reconstruction (such as GCS), CME propagation or arrival-time models |
| Solar X-ray Radiation | Solar X-ray emission, especially soft X-ray irradiance | Processing solar X-ray irradiance or spectra (such as GOES XRS), solar X-ray image analysis |
| Solar EUV | Solar extreme-ultraviolet radiation | EUV irradiance processing or models, analysis of solar EUV images or spectra; not an EUV model used only to drive another calculation (Field 22, rule 6) |

### Solar wind and heliosphere

| Term (group) | Rough description | Code that earns it |
|---|---|---|
| Solar Wind | Continuous outflow of plasma and magnetic field from the Sun | Solar wind models (such as WSA or ENLIL-type), solar wind classification, source-region analysis |
| Solar Wind Plasma | The plasma of the solar wind; the ontology characterises it by density, velocity and the IMF (meaning under review) | See *Under review* |
| Interplanetary Magnetic Field | The Sun's magnetic field carried outward by the solar wind | IMF analysis, sector-boundary or Parker-spiral calculations, IMF propagation to Earth |
| Solar Wind Shock | Shock in the solar-wind flow; the ontology's alternative labels include bow shock | Shock detection, shock-normal or Rankine–Hugoniot analysis, bow-shock position models |
| Foreshock | Region upstream of the bow shock filled with reflected ions and waves | Foreshock ion or wave analysis, foreshock boundary geometry |
| Sheath | Compressed region behind a shock; the ontology places it in interplanetary space, so the sheath ahead of a CME | Sheath identification or analysis in in-situ data |
| Flux Rope | Twisted magnetic structure, such as the magnetic cloud inside an interplanetary CME | Flux-rope fitting or reconstruction (force-free, Grad–Shafranov), magnetic-cloud identification |
| Termination Shock | Boundary where the solar wind slows to subsonic speed, at the edge of the heliosphere | Outer-heliosphere models, analysis of termination-shock crossings |

### Magnetosphere

| Term (group) | Rough description | Code that earns it |
|---|---|---|
| Geomagnetic Storm | Global disturbance of the magnetosphere driven by the solar wind, with a growing ring current | Dst, SYM-H or SMR computation; storm detection or phase identification; a function whose purpose is a storm-time effect |
| Substorm | Explosive release of energy stored in the magnetotail, with sudden auroral brightening | Substorm-onset detection or onset lists, substorm models |
| Dayside Reconnection | Reconnection between the interplanetary and Earth's magnetic fields at the dayside magnetopause | Reconnection-rate or X-line calculations at the magnetopause, flux-transfer-event analysis |
| Near-Earth Reconnection | Reconnection at the near-Earth neutral line in the magnetotail | Neutral-line identification, near-Earth tail reconnection analysis |
| Tail Reconnection | Reconnection in the magnetotail generally | Magnetotail reconnection analysis or simulation |
| Magnetopause Current | Current on the magnetopause that confines Earth's magnetic field | Magnetopause current or position models |
| Region 1 Current | Field-aligned current on the poleward side of the auroral oval, linking the magnetosphere and ionosphere | Field-aligned current maps, Region 1/Region 2 identification |
| Wave-Particle Interaction | Exchange of energy between plasma waves and charged particles, such as radiation-belt electrons scattered by chorus waves | Diffusion coefficients, quasi-linear or test-particle wave–particle calculations, wave-driven loss or acceleration models |
| Particle Precipitation | Energetic particles from the magnetosphere or the Sun entering the upper atmosphere | Precipitation models or maps, precipitating-flux analysis, energy deposition by precipitating particles |
| Magnetospheric Mass Weighting | Change in the magnetosphere's ion mass from ionospheric outflow (meaning under review) | See *Under review* |
| Surface Interactions | Interaction of space plasma with bodies that lack a global magnetic field | Plasma–surface or exosphere interaction models for such bodies |
| Induced Magnetic Fields (Surface Interactions) | Magnetic fields induced around unmagnetised bodies such as Venus, Mars or icy moons | Induced-magnetosphere or induction models |

### Ionosphere and thermosphere

| Term (group) | Rough description | Code that earns it |
|---|---|---|
| Current System | Large-scale electric currents in the ionosphere | Ionospheric current calculations not specific to one member |
| Auroral Electrojet (Current System) | Strong east–west current in the auroral oval | Computing, or reading and processing as the code's purpose, the AE/AU/AL or SME/SMU/SML indices |
| Equatorial Electrojet (Current System) | Daytime eastward current along the magnetic equator | Electrojet strength from equatorial magnetometers, electrojet models |
| Hall Current (Current System) | Ionospheric current perpendicular to both the electric and magnetic fields | Hall conductance or current calculations |
| Pedersen Current (Current System) | Ionospheric current along the electric field, across the magnetic field | Pedersen conductance or current calculations |
| Solar Quiet Current (Current System) | The regular daily (Sq) dayside current system, driven by atmospheric tides | Sq variation models, quiet-day curves as the code's purpose |
| Substorm Current Wedge (Current System) | Current that diverts magnetotail current through the ionosphere during a substorm | Wedge models or inversions from magnetometer data |
| Ionization | Production of ions and free electrons in the upper atmosphere | Ionization-rate or ion-pair production calculations |
| Primary Ionization (Ionization) | Ionization by the incoming photon or particle itself | Calculations that separate primary from secondary ionization |
| Secondary Ionization (Ionization) | Ionization by the energetic electrons that primary ionization releases | Calculations that separate primary from secondary ionization |
| Recombination | Loss of ions and electrons as they recombine | Recombination rates, ionospheric chemistry loss terms |
| Ion Outflow | Upward escape of ionospheric ions into the magnetosphere | Outflow flux calculations or models |
| Fountain | Plasma lifted at the magnetic equator and spread along field lines, forming the equatorial ionization anomaly | Models or analysis of the equatorial ionization anomaly |
| Joule Heating | Heating of the upper atmosphere by ionospheric currents | Joule heating rate calculations |
| Poynting Flux | Flow of electromagnetic energy into the ionosphere | Poynting flux from electric and magnetic field data or models |
| Ion Drag | Force that moving ions exert on the neutral atmosphere through collisions | Ion-drag force terms |
| Ion-Neutral Collision | Collisions between ions and neutral particles | Ion–neutral collision frequency calculations |
| Momentum Transfer | Exchange of momentum between the ionosphere and the thermosphere | Ion–neutral momentum coupling terms |
| Thermospheric Wind | Winds of the neutral upper atmosphere | Thermospheric wind models (such as HWM), wind retrievals from Fabry–Perot interferometers |

### Aurora and ionospheric structures

Every term here belongs to the group `Ionization Feature`. Code earns a term when it detects, classifies,
maps or models that specific structure: in all-sky or satellite images and photometer data for auroral
forms, in TEC maps or radar data for density structures, in ion-drift data for flows. Code that handles
these structures in general earns `Ionization Feature` alone.

| Term | Rough description |
|---|---|
| Ionization Feature | The group: localised structures in the aurora and in ionospheric plasma density |
| Broadband Aurora | Aurora from electrons with a wide spread of energies |
| Diffuse Aurora | Wide, faint aurora from electrons scattered out of the magnetosphere |
| Monoenergetic Aurora | Discrete aurora from electrons accelerated to a narrow energy range |
| Proton Aurora | Aurora produced by precipitating protons |
| Pulsating Aurora | Patches of aurora that switch on and off every few seconds |
| Quiet Arc | Stable east–west auroral arc in quiet conditions |
| Morning-side Arc | Auroral arc in the morning sector |
| Polar Cap Arc | Auroral arc inside the polar cap, poleward of the main oval |
| Throat Aurora | Auroral form reaching poleward from the dayside oval |
| Poleward Boundary Intensification (PBI) | Brightening at the poleward edge of the nightside auroral oval |
| Poleward Moving Auroral Form (PMAF) | Dayside auroral form that moves poleward, linked to dayside reconnection |
| Strong Thermal Emission Velocity Enhancement (STEVE) | Narrow purple-white arc equatorward of the auroral oval, linked to fast subauroral ion flow |
| Cusp | The dayside cusp, where magnetosheath plasma reaches the ionosphere directly |
| Polar Cap Patch | Island of enhanced plasma density drifting across the polar cap |
| Tongue Of Ionization | Stream of dense dayside plasma drawn into the polar cap |
| Storm-Enhanced Density (SED) | Plume of enhanced plasma density at mid-latitudes during storms |
| Subauroral Ion Drift (SAID) | Narrow, very fast westward ion flow just equatorward of the auroral oval |
| Subauroral Polarization Stream (SAPS) | Broader region of westward flow in the subauroral ionosphere |
| Streamer | Meaning under review — see *Under review* |

## Provenance

- Term names and groups generated from `hk_phenomenon.ttl` at commit `74f1d1b` (2026-09-14), where only
  `Ion Drag` carries a `skos:definition`.
- Rough descriptions hand-written for HSSI on 2026-11-22 and moved here from the Field 22 guide on
  2026-12-21. Replace each with the ontology's definition once it has one.
