# SEAPOPYM climate projections — zooplankton and micronekton biomass under CMIP6 scenarios, 1959–2087

This repository documents the climate projections of zooplankton and micronekton biomass simulated with
SeapoPym for BioEcoOcean Deliverable D3.3, *Zooplankton EOV modelling* (Section 5,
https://doi.org/10.5281/zenodo.25329198). **The data are not stored here: they are archived on Zenodo,
https://doi.org/10.5281/zenodo.25388973.**

The projections give the monthly biomass of eight functional groups, two of mesozooplankton and six of
micronekton, on a global 1° grid from 1959 to 2087, under two climate models and three emission scenarios.
Only the SeapoPym simulations are distributed.

## Forcings

SeapoPym was forced by bias-corrected global projections of ocean physics and biogeochemistry (NEMO-PISCES, 1°,
monthly) under two CMIP6 climate models, CNRM-ESM2-1 and IPSL-CM6A-LR: a historical run (1959–2014) continued by
SSP1-2.6, SSP2-4.5 and SSP5-8.5 (2015–2087) (Guihou et al., in preparation). The forcings are not distributed
with this record; they are available upon request from S. Albernhe (Mercator Ocean International, albernhesarah@gmail.com).

## Functional groups and models

| Variable | Group | Layer by day → by night |
|---|---|---|
| `zooplankton_resident` | epipelagic resident mesozooplankton | epipelagic → epipelagic |
| `zooplankton_migrant` | migrant mesozooplankton | upper mesopelagic → epipelagic |
| `micronekton_epipelagic` | epipelagic micronekton | epipelagic → epipelagic |
| `micronekton_upper_mesopelagic` | upper mesopelagic resident micronekton | upper mesopelagic → upper mesopelagic |
| `micronekton_migrant_upper_mesopelagic` | upper mesopelagic migrant micronekton | upper mesopelagic → epipelagic |
| `micronekton_lower_mesopelagic` | lower mesopelagic resident micronekton | lower mesopelagic → lower mesopelagic |
| `micronekton_migrant_lower_mesopelagic` | lower mesopelagic migrant micronekton | lower mesopelagic → upper mesopelagic |
| `micronekton_highly_migrant_lower_mesopelagic` | lower mesopelagic highly migrant micronekton | lower mesopelagic → epipelagic |

- **Zooplankton**: the two groups of the migrant zooplankton model, configuration M2 (Lehodey et al., in
  preparation; configurations archived in https://github.com/BioEcoOcean/SEAPOPYM-zooplankton). Its parameters
  were calibrated again with the same method on the 1998–2014 climatology of each climate model, whose forcing
  differs from that of the original calibration.
- **Micronekton**: the six groups of SEAPODYM-LMTL (Lehodey et al., 2010, 2015), with the parameters of the
  operational Copernicus Marine product GLOBAL_MULTIYEAR_BGC_001_033, whose energy transfer coefficients were
  optimised against acoustic data (Lehodey et al., 2015). They were not optimised again: a new estimate would
  rescale the micronekton stocks but would not change their relative changes under the scenarios.
- **Numerics**: both communities run in the full form of the model, with horizontal transport by currents
  (MUSCL scheme, van Leer limiter, diffusion 5 m² s⁻¹) and an age structure in cohorts (one day wide for
  zooplankton, ten days for micronekton). Forward Euler at a 12-hour step, on daily forcings interpolated
  linearly between the monthly means. Spin-up: equilibrium without transport on the 1959–1968 climatology, then
  ten cyclic years with transport and cohorts; each scenario starts from the state of the historical run on
  1 January 2015.

The parameters, settings and provenance of every run are stored in the global attributes of the NetCDF file
(`parameters`, `settings`, `provenance`, as JSON).

## Data structure

One NetCDF file (CF-1.10, 9.1 GB, compressed), dimensions `model` (CNRM, IPSL) × `scenario` (ssp126, ssp245,
ssp585) × `time` (1548 months, January 1959 – December 2087, dated mid-month) × `latitude` (180, −89.5 to
89.5) × `longitude` (360, −179.5 to 179.5).

- **Biomass**: the eight variables above, monthly mean carbon biomass in g C m⁻² (multiply by 10 for wet weight,
  attribute `carbon_to_wet_weight`).
- **Grid variables**: `cell_area` (m², to compute stocks), `domain` (0 land, 1 ocean beyond ±87° not simulated,
  2 simulated), `layer_present` (1 where a vertical layer exists), `time_bnds`.

**Read before use** (global attribute `comment`):

1. Each scenario carries the historical run (1959–2014) in front of it, so that every series runs without a
   break from 1959 to 2087. The historical months are the same in the three scenarios: they are one run
   repeated. The coordinate `period` tells the historical months (0) from the scenario's (1).
2. Cells beyond 87° of latitude are ocean but were not simulated: they are missing, as land is; `domain` tells
   them apart.
3. A group is zero, not missing, where its layer is absent, on the shelves: see `layer_present`.
4. Currents were capped at 0.55 m s⁻¹ so that the step could be 12 hours. This changes the biomass by up to a
   factor 1.5 in a few places (east of the Bahamas, and beyond 80° N for the epipelagic micronekton); global
   stocks are unchanged to 1e-4.
5. The micronekton spin-up leaves a slow drift beyond 80° N, about 0.03 % of its stock, in the first years of
   the historical run.
6. The last forcing month is held after its 16th day, in December 2014 and December 2087.

## Reading the data

The file is chunked by month: read it by time slices or by region, not all at once (19 GB uncompressed).

```python
import xarray as xr

ds = xr.open_dataset("climate_projections_seapopym.nc")

# One continuous series, 1959-2087: one climate model, one scenario
zoo = (ds.zooplankton_resident + ds.zooplankton_migrant).sel(model="CNRM", scenario="ssp585")

# Global stock of a group (Tg C), monthly then annual
area = ds.cell_area.fillna(0)
b = ds.micronekton_epipelagic.sel(model="IPSL", scenario="ssp245")
stock = (b * area).sum(("latitude", "longitude")) * 1e-12
annual_stock = stock.groupby("time.year").mean()
```

## Citation

Please cite the Zenodo record and BioEcoOcean Deliverable D3.3 (Albernhe et al., 2026) when using these
projections, with SeapoPym (Lehodey et al., 2026) and the forcings (Guihou et al., in preparation):

> Lehodey, J., Albernhe, S., Lehodey, P., Guihou, K., Temple Boyer, J., and Ciavatta, S.: SEAPOPYM climate
> projections: zooplankton and micronekton biomass under CMIP6 scenarios, 1959–2087, Zenodo,
> https://doi.org/10.5281/zenodo.25388973, 2026.

## Licence

The data are distributed under the Creative Commons Attribution 4.0 International licence (CC BY 4.0), and so is
this documentation.

## Funding

This work was partly funded by the BioEcoOcean project, which has received funding from the European Union's
Horizon Europe research and innovation programme (Innovation Action) under grant agreement No 101136748.

## References

Albernhe, S., Laforge, A., Lehodey, J., Lehodey, P., Guihou, K., Temple Boyer, J., and Ciavatta, S.: Zooplankton
EOV modelling, BioEcoOcean Deliverable D3.3, https://doi.org/10.5281/zenodo.25329198, 2026.

Guihou, K., et al.: Assessing future ocean conditions for tuna population modelling: tailored bias-corrected
global projections of ocean physics and biogeochemistry, in preparation.

Lehodey, J. V., Lehodey, P., Mignot, A., Ganachaud, A., Albernhe, S., and Nicol, S.: Data-driven modeling of
global epipelagic and migrant mesopelagic zooplankton groups (provisional title), in preparation.

Lehodey, J. V., Mignot, A., Ganachaud, A., Albernhe, S., and Nicol, S.: SeapoPym v0.1: implementation of the
SEAPODYM low and mid trophic levels in Python with a flexible optimization framework, Geosci. Model Dev., 19,
8349–8366, https://doi.org/10.5194/gmd-19-8349-2026, 2026.

Lehodey, P., Murtugudde, R., and Senina, I.: Bridging the gap from ocean models to population dynamics of large
marine predators: a model of mid-trophic functional groups, Prog. Oceanogr., 84, 69–84,
https://doi.org/10.1016/j.pocean.2009.09.008, 2010.

Lehodey, P., Conchon, A., Senina, I., Domokos, R., Calmettes, B., Jouanno, J., Hernandez, O., and Kloser, R.:
Optimization of a micronekton model with acoustic data, ICES J. Mar. Sci., 72, 1399–1412,
https://doi.org/10.1093/icesjms/fsu233, 2015.
