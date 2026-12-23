# Field 22 — Related Phenomena

**Level:** OPTIONAL · **API:** `relatedPhenomena[]` · **Change class:** enrich-only
**Vocabulary:** `/api/models/Phenomena/rows/all/` · **Source:** Helio-KNOW phenomenon ontology
**Filter tab:** Phenomena (tab coded, currently disabled) · **Free-text search tier:** T3 · **Field-search code:** `phenomena`

> **Source of truth.** The Helio-KNOW phenomenon ontology,
> [`hk_phenomenon.ttl`](https://github.com/rmcgranaghan/Helio-KNOW/blob/main/data-models/hk_phenomenon.ttl), is the master list of
> phenomena: its labels are this field's values and its tree gives the groups. This file is only HSSI's
> guide to choosing among them. Rough descriptions of each term are kept separately in
> `sources/phenomena-terms.md`; they are working notes for classification, not scientific definitions.

> **Status: approved, not yet live.** This version assumes HSSI's Phenomena rows have been replaced by the
> 64 phenomena of the Helio-KNOW ontology. Merge it together with that vocabulary migration, not before.
> Until the migration ships, the live vocabulary is still the seven legacy values (see *Legacy values*),
> and rule 1 still governs: never submit a value that is not a live row.

## What it is

**Type:** Multi-select dropdown (**closed** controlled vocabulary — custom entries are rejected)

**What it is:** The phenomena the software supports science functionality for.

**Where the vocabulary comes from:** the Helio-KNOW phenomenon ontology,
[`hk_phenomenon.ttl`](https://github.com/rmcgranaghan/Helio-KNOW/blob/main/data-models/hk_phenomenon.ttl).
Every concept the ontology types `hk:Phenomenon` (or `hkp:PrincipalPhenomenon`) is one row. The row's
`name` is the concept's `skos:prefLabel`, word for word, so the list can be regenerated straight from
the ontology. Rows do not yet carry the concept's URI: HSSI rows have an `identifier` field that could
hold it, but storing it is left to a later version. The ontology's
properties (such as B-field) and equations are not phenomena and are not rows. Neither is its umbrella
concept `hk:SpaceWeather`, which contains nearly everything and so distinguishes nothing.

**How to fill it:** Select phenomena from the controlled vocabulary below. The API path is strict:
`related_phenomena` resolves through `_get_graph_list_item`, which raises `Unknown value` on anything not
in the list. A phenomenon the software supports that has no row belongs in **Keywords** (Field 16, the
open vocabulary), not here.

**Level:** OPTIONAL on the live form (the form source declares `RequirementLevel.OPTIONAL`); older guidance
that grouped it with Fields 4 and 5 as RECOMMENDED was wrong.

<!-- vocab:Phenomena begin -->
**Possible Values (proposed)** — *64 values, from `hk_phenomenon.ttl` at commit `74f1d1b` (2026-09-14). Not yet live: once HSSI loads them, live `/api/models/Phenomena/rows/all/` is authoritative.*

- Auroral Electrojet
- Broadband Aurora
- Burst
- Coronal Mass Ejection
- Current System
- Cusp
- Dayside Reconnection
- Diffuse Aurora
- Equatorial Electrojet
- Flare
- Flux Rope
- Foreshock
- Fountain
- Geomagnetic Storm
- Hall Current
- Induced Magnetic Fields
- Interplanetary Magnetic Field
- Ion Drag
- Ion Outflow
- Ion-Neutral Collision
- Ionization
- Ionization Feature
- Joule Heating
- Magnetopause Current
- Magnetospheric Mass Weighting
- Momentum Transfer
- Monoenergetic Aurora
- Morning-side Arc
- Near-Earth Reconnection
- Particle Precipitation
- Pedersen Current
- Polar Cap Arc
- Polar Cap Patch
- Poleward Boundary Intensification (PBI)
- Poleward Moving Auroral Form (PMAF)
- Poynting Flux
- Primary Ionization
- Proton Aurora
- Pulsating Aurora
- Quiet Arc
- Recombination
- Region 1 Current
- Secondary Ionization
- Sheath
- Solar EUV
- Solar Quiet Current
- Solar Wind
- Solar Wind Plasma
- Solar Wind Shock
- Solar X-ray Radiation
- Storm-Enhanced Density (SED)
- Streamer
- Strong Thermal Emission Velocity Enhancement (STEVE)
- Subauroral Ion Drift (SAID)
- Subauroral Polarization Stream (SAPS)
- Substorm
- Substorm Current Wedge
- Surface Interactions
- Tail Reconnection
- Termination Shock
- Thermospheric Wind
- Throat Aurora
- Tongue Of Ionization
- Wave-Particle Interaction
<!-- vocab:Phenomena end -->

The rows are flat in the API (no `Parent:Child` form), but the ontology arranges them in a tree. Six rows
are **groups** that contain others (see *Classification reference*), and choosing a member means also
choosing its group (rule 8).

Three names above are corrected versions of ontology labels at commit `74f1d1b` that need a fix. HSSI
loads them corrected rather than waiting for the ontology, and they will match once it is fixed: `Cusp` (the ontology labels it "Ionization Feature", duplicating a group's name),
`Solar Wind Plasma` (no label), and `Strong Thermal Emission Velocity Enhancement (STEVE)` (a stray space
before the closing parenthesis). Names must be unique, because the lookup takes the first row that matches.

`Coronal Heating`, `Solar Corona` and `Coronal Holes` are **not** values.

### Legacy values

Before the migration, the vocabulary was seven hand-chosen values. The migration moves stored records to
the new terms and then deletes the seven legacy rows, so a legacy value is no longer a valid submission.
Records map as below. A mapped value is a starting point, not a verdict: re-derive it under rules 1–8, because a finer
term may now fit better (a "storm" package that computes AE belongs under `Auroral Electrojet`).

| Legacy value | Starting point |
|---|---|
| Coronal Mass Ejections | `Coronal Mass Ejection` + its group `Burst` |
| Geomagnetic Storms | `Geomagnetic Storm` |
| Solar Flares | `Flare` + its group `Burst` |
| Solar Wind | `Solar Wind` |
| X-ray emission | `Solar X-ray Radiation` |
| Coronal Heating | No term. A Keywords candidate for `coronal heating`, plus an ontology-gap note (rule 1) |
| Solar Corona | No term: the ontology treats the corona as a region, carried by Field 5's `Corona`. Re-derive the field without it |

## Why it exists

Some searchers start from a phenomenon — a flare, a storm, the solar wind, an aurora — rather than from a
region or a technique, and this field is how the catalogue answers them. A correct value returns software
built to analyse, model, or detect that phenomenon. A padded value (every phenomenon the software could in
principle be applied to, or the phenomena of a library it wraps) fills those result lists with tools that
do nothing specific for the phenomenon, and an arbitrary subset gives unhelpful hits in some filters and
unexplained misses in others.

The ontology's terms are finer than the old seven, and they cover the ionosphere, thermosphere and
magnetosphere, which the old list did not. Software such as an auroral-electrojet reader or a
thermospheric wind model, which previously had to be left empty, can now be described. Most entries still
correctly carry few values.

## How it appears on the site

- **Detail page:** in the "Science Context" section, as "Related Phenomena" — one tag per stored row
  showing the row `name` (the raw identifier if the name is `UNKNOWN`). A row with an identifier links to
  it; the phenomena rows carry none in this version, so they render as plain tags. Tags appear in stored
  order.
- **Filter:** a Phenomena tab exists in the frontend code but is disabled (commented out of the filter
  menu), so the field drives no sidebar filter today.
- **Free-text search:** tier T3 (`related_phenomena__name`).
- **Field search:** `phenomena:"…"` matches `related_phenomena__name__icontains`.
- **JSON-LD:** each row is emitted in `keywords` as a `DefinedTerm` with description `relatedPhenomena`.

## Rubric: include / exclude

Apply per candidate, top to bottom; stop at the first rule that fires, except rule 8, which runs for every
term that passes. Walk the *Classification reference* group by group on every extraction and refresh.

1. **Only live rows; anything else goes to Keywords.** A value must be an exact row of the live
   `/api/models/Phenomena/rows/all/` vocabulary. A phenomenon the software genuinely addresses that has no
   row (solar energetic particles, cosmic-ray cutoff, a plasma instability) is a candidate for Keywords
   (Field 16), whose own rules decide whether it earns a keyword (its rule 12 limits new keyword rows);
   it is never forced onto the nearest row by name. Either way, record it in the dossier as
   `Ontology gap: <phenomenon>`, so it can be proposed for the ontology. Fires on: a candidate that is not
   a live row.

2. **A wrapper has no phenomena of its own.** Software with no phenomenon-specific code — a bridge that
   runs another library, a templating or I/O layer — gets none, whatever the wrapped library covers.
   Fires on: the only link to the phenomenon is the reach of a library the software calls. Record the
   rows as rejected so they are not re-inherited.

3. **The arbitrariness test.** If the software's relation to every candidate is identical and indirect,
   no principled subset exists: select none. Fires on: no fact about the software explains why it would
   carry one term and not another.

4. **A technique is not a phenomenon; downstream use does not count.** Software that implements a general
   method (flow tracking, coordinate conversion, a climatological model interface) does not carry the
   phenomena its outputs are later used to study. Fires on: the connection to the phenomenon runs through
   a consumer of the software's output, one or more steps removed, and no source states it.

5. **Include a phenomenon the software analyses, models, or detects as a primary function.** Evidence is
   code that works on the phenomenon itself: detecting or classifying events (flare lists, auroral-form
   classification), computing its standard diagnostics (Dst or SMR for storms, AE or SML for the auroral
   electrojet), modelling or simulating it (the solar wind out to 1 AU, thermospheric winds), processing
   its defining measurement (soft X-ray irradiance for `Solar X-ray Radiation`, the AE index for
   `Auroral Electrojet`), or a function whose whole point is a phenomenon-specific effect (a Kp-dependent
   storm-time cutoff correction). The software need not name the phenomenon in prose when the code
   computes it; state the inferential step in the dossier. For a comprehensive physics model, a primary
   function is a process its own documentation says it is built to study, or one it gives dedicated code
   (a parameterisation, a solver, a configuration switch); a term that merely appears in its equations
   (a chemistry loss rate, a heating term in the energy equation) is not. Fires on: such code or a
   primary source stating that capability.

6. **An activity index or driver used only as an input is not the phenomenon.** A general climatology
   or index interface that takes ap, Kp, or Dst as a parameter across all activity levels does not carry
   `Geomagnetic Storm`, and a model that computes a solar EUV spectrum from F10.7 only to drive its own
   ionization does not carry `Solar EUV`. Fires on: the index or driver only parameterises a model built
   for something else (rule 5's storm-time function is the contrast case).

7. **Choose the most specific term the evidence supports.** Software that computes Hall and Pedersen
   conductances carries `Hall Current` and `Pedersen Current`, not just `Current System`. Never add a
   broader term to hedge, and never add several siblings to mean "the whole group". Use the group by
   itself only when the code works on the group as a whole and no member fits (rule 8).

8. **Add each chosen term's group — always.** For every term that passes rule 5 and belongs to a group in
   the *Classification reference*, also list the group: `Flare` brings `Burst`, `Auroral Electrojet`
   brings `Current System`, `Polar Cap Patch` brings `Ionization Feature`. The API is flat and the filter
   does not inherit, so without the group the entry is invisible to anyone browsing at that level. A
   group never implies its members; each member needs its own evidence. This matches Field 4 rule 10 and
   Field 5 rule 5. Exception: do not add a group for a term listed under *Under review* as misplaced.
   Fires on: any grouped term in the final set.

9. **Decide independently of Field 5.** `Solar Wind` is a row in both vocabularies; the Region row is a
   place, the Phenomena row a process. The ontology records where each phenomenon occurs
   (`hk:occursIn`), which may cross-check Field 5 but never decides it. The same evidence can
   legitimately fill Field 5 and leave this field empty.

10. **Incumbents are re-derived.** On a refresh give every stored row its own verdict under rules 1–9.
    Keep a row the evidence supports; add a row that now passes; clear a row that fails (an inherited
    "typical use case", a downstream application, an arbitrary subset). A stored value a fair reading of
    the evidence supports is kept — removal needs evidence that it is wrong, not that it is arguably
    imprecise. A legacy value is re-derived from its starting point in *Legacy values*.

11. **Empty is a legitimate outcome.** Never invent a phenomenon. An empty field with the reference
    walked and the near-misses recorded is correct for much software; an unexamined blank is the only
    defect.

## Ask the user only when

Nothing — the rubric decides every known case. A phenomenon with no row is a Keywords candidate plus an
`Ontology gap:` note (rule 1), not a question.

## Where to find it, and traps

**Sources, in priority order:**
1. The code: event detection, phenomenon-specific diagnostics, models and simulations of the phenomenon,
   processing of its defining measurement.
2. The project's own description, README and docs.
3. The reference publication and the algorithm papers the docs name.
4. The software's institutional home, when the code computes that home's phenomenon (the analysis package
   of a storm-research centre that computes storm indices).

### Classification reference

**Term descriptions** are in `sources/phenomena-terms.md`: a rough, plain-language description of each
of the 64 terms and the kind of code that typically earns it. Read it when walking the reference. The
descriptions are working notes for matching software to terms, not scientific definitions; the
ontology is the master, and its own definitions replace them as they are added.

**Groups.** Each group row contains the rows listed beside it (rule 8). The groups come from the
ontology's tree (`skos:broader` and `skos:narrower`); its umbrella concept `hk:SpaceWeather` is left out.

| Group | Members |
|---|---|
| Burst | Coronal Mass Ejection, Flare |
| Current System | Auroral Electrojet, Equatorial Electrojet, Hall Current, Pedersen Current, Solar Quiet Current, Substorm Current Wedge |
| Ionization | Primary Ionization, Secondary Ionization |
| Ionization Feature | Broadband Aurora, Cusp, Diffuse Aurora, Monoenergetic Aurora, Morning-side Arc, Polar Cap Arc, Polar Cap Patch, Poleward Boundary Intensification (PBI), Poleward Moving Auroral Form (PMAF), Proton Aurora, Pulsating Aurora, Quiet Arc, Storm-Enhanced Density (SED), Streamer, Strong Thermal Emission Velocity Enhancement (STEVE), Subauroral Ion Drift (SAID), Subauroral Polarization Stream (SAPS), Throat Aurora, Tongue Of Ionization |
| Solar Wind Shock | Magnetopause Current, Near-Earth Reconnection, Region 1 Current, Tail Reconnection (placement under review) |
| Surface Interactions | Induced Magnetic Fields |

All other rows stand alone.

### Under review

These ontology entries are being raised with the ontology's maintainer. Until each is settled:

- **Do not select** `Streamer` (the ontology groups it with auroral features, but its observing instruments
  are coronagraphs, so it may mean a coronal streamer), `Solar Wind Plasma` (overlaps `Solar Wind`; use
  `Solar Wind`), or `Magnetospheric Mass Weighting` (meaning unconfirmed). Treat the phenomenon as a
  Keywords candidate instead.
- **Select, but do not add the group** for `Magnetopause Current`, `Near-Earth Reconnection`,
  `Region 1 Current` and `Tail Reconnection`. The ontology places them under `Solar Wind Shock`, which
  does not contain them physically.
- `Sheath` is selectable for the interplanetary sheath ahead of a CME. Whether it also covers the
  magnetosheath is open; until then, treat magnetosheath work as a Keywords candidate.
- `Interplanetary Magnetic Field` sits under the ontology's B-field property rather than a phenomenon
  group, so it has no group to add.

Remove each item from this list when the ontology fixes it.

**Verification steps:**
- Fetch and print the live vocabulary:
  `curl -s <target>/api/models/Phenomena/rows/all/ | python3 -c 'import json,sys; [print(r["name"]) for r in json.load(sys.stdin)["data"]]'`.
- For each kept term, cite the function, module, or passage; for each near-miss, record why it fails.
- For each group added under rule 8, name the member that brought it.
- When a term sweep drives a claim, read every match: a search for `CME` also matches identifiers such as
  `RCMEq`, a search for `storm` also matches `Storm-Enhanced Density` and may match only an institution's
  name, and `arc` or `patch` match ordinary words.

**Traps:**
- **Names are singular and follow the ontology:** `Coronal Mass Ejection`, `Geomagnetic Storm`, `Flare`,
  `Solar X-ray Radiation`. The legacy plurals and names fail on submission.
- **`Coronal Heating`, `Solar Corona`, `Coronal Holes` and `Space Weather` are not rows.**
- **Region and phenomenon are different questions** (rule 9).
- **A group is not a shortcut** (rule 7): `Ionization Feature` alone does not describe an aurora package
  whose code detects pulsating aurora.
- **An institution or program name is not evidence** by itself; what the code computes is.
- **A value no source states and no code computes is an inference dressed as metadata** — pyflct's
  `Solar Flares` rested only on what flow maps are later used for.

## Payload and roundtrip notes

- **Key:** `relatedPhenomena` — an array of exact row names.
- **Binding:** graph-list lookup; a value without a colon matches `name__iexact` and takes the first row.
  Names must therefore be unique (see the `Cusp` fix above). An unknown value raises
  `Unknown value '<value>'` and rejects the whole atomic request.
- **Order is stored data.** `related_phenomena` is a sorted many-to-many field (sortedm2m); the order sent
  is the order stored and returned. On a refresh, preserve the stored order and append new rows after it.
  List each group directly after its first member.
- **PATCH replaces the whole list.** Enrichment sends the stored rows plus the new ones; an approved
  removal sends the complete final list. `[]` or `null` clears the field; an omitted key is unchanged.
- **Legacy values** are never re-sent once the new vocabulary is live; send their re-derived terms
  (*Legacy values*).

## Worked examples

- **Bridge to SolarSoft (hissw).** Four solar phenomena were stored as "typical SSW use cases". The package
  implements no phenomenon-specific science; its relation to every candidate is identical. Rules 2 and 3:
  all are cleared, while Field 5 keeps `Solar Environment` (rule 9).
- **Global geospace model analysis package (Kaipy).** It computes Dst and SMR, computes the SME/SML/SMU
  auroral-electrojet indices, and simulates the solar wind. Rule 5 adds `Geomagnetic Storm`,
  `Auroral Electrojet` and `Solar Wind`; rule 8 adds `Current System`. `Substorm` is not added: computing
  SML is not detecting substorms. `Coronal Mass Ejection` is rejected because its term matches were
  identifiers, not CME code.
- **AE index reader (AEindex).** It reads and plots the AE, AU, AL and AO indices. Under the legacy list
  it was correctly empty: `Geomagnetic Storms` was the only candidate, and AE measures the electrojet, not
  a storm. Rule 5 now adds `Auroral Electrojet`, because the AE index is that current's defining
  measurement, and rule 8 adds `Current System`. `Substorm` is not added, since the code identifies no
  substorms.
- **Solar proton ionization rates (SolarProtons).** It turns GOES proton fluxes into atmospheric
  ionization rates for climate models. Under the legacy list it was correctly empty. Rule 5 now adds
  `Particle Precipitation` (the code computes the energy that precipitating protons deposit) and
  `Ionization` (it produces ionization rates). The ionization rate is not split into primary and
  secondary, so rule 7 stops at `Ionization`. Solar proton events themselves have no row: a Keywords
  candidate plus `Ontology gap: solar energetic particles` (rule 1). `Flare` and `Coronal Mass Ejection` stay rejected:
  the code handles the particles, not the eruption.
- **Magnetospheric coordinate and cutoff library (python-magnetosphere).** A function exists to correct
  cutoff rigidity for Kp and local time — a storm-time effect and that function's whole purpose. Rule 5
  records `Geomagnetic Storm`; cosmic rays and cutoff rigidity have no row: Keywords candidates, each
  with an `Ontology gap:` note (rule 1).
- **Ionospheric fluid-electrodynamic model (GEMINI).** Its documentation names auroral effects on the
  ionosphere, and it has dedicated code for precipitating-electron ionization (`fang.f90`), Hall and
  Pedersen conductivities and the currents solved from them, ion-neutral collision frequencies, and an
  optional equatorial ionization anomaly mode. Rule 5 adds `Particle Precipitation`, `Ionization`,
  `Hall Current`, `Pedersen Current`, `Ion-Neutral Collision` and `Fountain`; rule 8 adds
  `Current System`. Its photoionization does not separate primary from secondary ionization, so rule 7
  stops at `Ionization`. `Solar EUV` is out under rule 6: its EUV spectrum is computed from F10.7 only to
  drive photoionization. Recombination and frictional heating are terms in its equations, not processes
  it is built to study (rule 5). Neutral winds are an input, so `Thermospheric Wind` is out too.
- **Horizontal wind climatology (HWM-93).** Under the legacy list the field was evidenced-empty. Its
  whole purpose is modelling the neutral wind, so rule 5 now adds `Thermospheric Wind`. Ap is an input
  switch, so rule 6 still keeps `Geomagnetic Storm` out.
- **Solar-wind instability classifier (SAVIC).** The solar wind is the medium whose kinetic behaviour it
  characterises, so rule 5 adds `Solar Wind`, decided separately from Field 5's `Solar Wind` row. The
  instabilities it classifies have no row: `plasma instabilities` is a Keywords candidate (rule 1).

## Provenance

- Vocabulary block `vocab:Phenomena` is regenerated by the `update-api-spec` skill (Step A); everything else is hand-written.
- Migrated from RSFF 568-591 on 2026-09-22.
- Rubric authored 2026-09-22 from prior guidance and past refresh decisions.
- 2026-11-22: proposed move of the vocabulary from seven hand-chosen values to the Helio-KNOW phenomenon
  ontology (`hk_phenomenon.ttl`, commit `74f1d1b`, 2026-09-14). The value list was generated from the
  ontology; the working descriptions, groups rule and new worked examples were written for this proposal.
  The AEindex and SolarProtons examples re-derive those dossiers' recorded reasoning under the new list.
- 2026-12-21: term descriptions moved to `sources/phenomena-terms.md`; storing ontology URIs deferred to a
  later version; legacy rows to be deleted at migration; Keywords wording aligned with Field 16 rule 12. Rules 5 and 6 and the
  GEMINI example added after dry runs on reesaurora, gemini3d and sunpy.
