# Broadband Afterglow Catalog of Short Gamma-Ray Bursts

This repository contains the observational data used in our paper:

> **Jet Energetics and Remnant Magnetism in Short Gamma-Ray Bursts from Binary Neutron-Star Mergers: A Statistical Study via Broadband Afterglow Modeling**

The catalog includes X-ray, optical/near-infrared, and radio afterglow measurements compiled from the literature and used for the broadband afterglow modeling presented in the paper.

## Files

### `xtable.csv`

X-ray afterglow measurements.

| Column | Description | Unit |
|---------|-------------|------|
| GRB | GRB name | |
| delta_t_hr | Time since burst | hr |
| nu_1e17Hz | Observing frequency | \(10^{17}\) Hz |
| Fx_uJy | Flux density | μJy |
| sigma_uJy | Flux uncertainty | μJy |

---

### `otable.csv`

Optical/NIR afterglow measurements.

| Column | Description | Unit |
|---------|-------------|------|
| GRB | GRB name | |
| delta_t_hr | Time since burst | hr |
| Telescope | Telescope or instrument | |
| Band | Observing filter | |
| Flux_uJy | Flux density | μJy |
| sigma_uJy | Flux uncertainty | μJy |

---

### `rtable.csv`

Radio afterglow measurements.

| Column | Description | Unit |
|---------|-------------|------|
| GRB | GRB name | |
| delta_t_hr | Time since burst | hr |
| Facility | Radio facility | |
| Frequency_GHz | Mean observing frequency | GHz |
| Flux_uJy | Flux density | μJy |
| sigma_uJy | Flux uncertainty | μJy |

---

## Missing values

Some measurements are upper limits and therefore have no associated uncertainty. In these cases,

- `Flux_uJy` contains the reported upper-limit value.
- `sigma_uJy` is left empty.

Users may identify upper limits by checking whether `sigma_uJy` is missing.

## Units

- Time: hours after GRB trigger
- Flux density: μJy
- X-ray frequency: \(10^{17}\) Hz
- Radio frequency: GHz


