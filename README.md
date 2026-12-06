# LSPBF: Large-Scale Photon Buildup Factor Database

> **Update notice:** The LSPBF database has been updated to version 2. This repository hosts the original release and is kept for reference. Please use the new version at [LSPBF v2](https://github.com/Pei-Sun-RSPC/LSPBF_v2).

LSPBF is an open-access, Monte Carlo based, database of photon buildup factors for point-kernel calculations, and radiation protection assessments, shielding structure  design.

The data are generated with an improved Monte Carlo method that includes complete physical processes, improving accuracy over the ANSI/ANS-6.4.3-1991 standard, especially at low energies and near atomic absorption edges.

## Data coverage

- **Materials:** 28, covering the elements and common media from the ANSI/ANS-6.4.3-1991 standard plus barite concrete and lead glass
- **Energy range:** 0.01-10 MeV on a 30-point standard grid, with additional sampling near characteristic absorption edges
- **Penetration depth:** up to 100 mean free paths (MFP)
- **Buildup factor types:** flux (F), exposure (E), and effective dose (D)
- **Geometric models:** infinite medium (IMM) and equivalent finite medium (FMM)

## Repository structure

| Path | Description |
| --- | --- |
| `FBUF_IMM` / `FBUF_FMM` | Flux buildup factors, infinite / finite medium |
| `EBUF_IMM` / `EBUF_FMM` | Exposure buildup factors, infinite / finite medium |
| `DBUF_IMM` / `DBUF_FMM` | Effective dose buildup factors, infinite / finite medium |
| `MAC_EPRDATA14.zip` | Mass attenuation coefficients converted from EPRDATA14 |
| `Parameters` | Material names, compositions, and MACs on the LSPBF energy grid |
| `Response_Function` | Flux-to-exposure and flux-to-effective-dose conversion coefficients |
| `LICENSE` | License text (MIT) |

Each buildup factor file stores data by material: a short header states the dosimetric type and geometric model, followed by one block per material with penetration depths (0-100 MFP) across the top and one row per energy point.

## Usage

Buildup factors are provided in tabular form; interpolate directly on the values rather than using geometric-progression fitting parameters. The applicable range is 0.01-10 MeV and depths up to 100 MFP.

## License

MIT License. Copyright (c) 2026 Pei-Sun-RSPC (E-Mail: sunpei22@gscaep.ac.cn).

## Citation

If you use this database in your research, please cite:

> Sun, P., Xing, L., Yin, L., Chang, Y., Wu, S., Zhong, B., Shen, H., Ying, Y. (2026). LSPBF: A new open-source large-scale photon buildup factor database. *Radiation Physics and Chemistry*, 245, 113827. https://doi.org/10.1016/j.radphyschem.2026.113827
