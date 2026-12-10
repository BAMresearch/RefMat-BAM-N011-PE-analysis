# RefMat BAM-N011 PE data

This directory contains raw in-house measurement data acquired during the characterization of the BAM-N011 reference material and during the homogeneity and stability studies. The data focus on the hydrodynamic diameter of polyethylene nanoparticles and consist of instrument-generated raw data and associated measurement records. Dynamic light scattering (DLS) was used to measure the hydrodynamic diameter of the particles in accordance with ISO 22412. Data processing, statistical evaluation, and the resulting assessment of homogeneity and stability are provided in the associated analysis repository: https://github.com/BAMresearch/RefMat-BAM-N011-PE-analysis

## Availability

It can be found as a dataset on Zenodo: https://zenodo.org/records/25050927

## Expected Contents

    2026-09-14_BAM-N011/
    DLS_Data_Stability_09_2023/
    DLS_Data_stability_00_2022/
    DLS_Data_stability_01_2024/
    DLS_Data_stability_02_2025/
    data_2025-07-02/
    data_2025-07-03/
    data_2025-07-07/
    data_2026-07-24/
    data_2026-07-27/
    data_2026-07-30/
    CITATION.cff
    LICENSE
    README.md

## Checksums

    md5sum -b data/RefMat-BAM-N011-PE-data-v1.0.0.zip

    c0f0679bbfeed4fd4866fb4ec9554cd6 *data/RefMat-BAM-N011-PE-data-v1.0.0.zip

    sha256sum -b RefMat-BAM-N011-PE-data-v1.0.0.zip

    725a3a8c3309b4dc22b5ad8113be3b8374435a3423f351b0b6ee2074e436e9c9 *RefMat-BAM-N011-PE-data-v1.0.0.zip

    b2sum -b RefMat-BAM-N011-PE-data-v1.0.0.zip

    d57d5ff517e19be8d8ca7210bf8ac91839dcc2289a8f1d9fd8a64606d3185c90f10df896467403e93e7a5779a49f84ed1ae1f704cef5bd4468f43e9ed46e5f04 *RefMat-BAM-N011-PE-data-v1.0.0.zip

## License

This dataset is licensed under the Creative Commons Attribution 4.0 International license (CC BY 4.0).

SPDX-License-Identifier: CC-BY-4.0

You are free to share and adapt the data for any purpose, including commercial purposes, provided that appropriate credit is given, a link to the license is provided, and any changes are indicated.

The full license text is available at:
https://creativecommons.org/licenses/by/4.0/legalcode

Unless otherwise stated, all files in this repository are covered by this license. Third-party materials, if any, are excluded from this license and remain subject to their respective terms.

## Recommended citation

Please cite the raw measurement data as follows:

Bundesanstalt für Materialforschung und –prüfung (BAM), Unter den Eichen 87, 12205 Berlin, Germany (2026).
Instrument-generated raw data from dynamic light scattering measurements for the characterization of the BAM-N011 reference material and the assessment of its homogeneity and stability.
Version 1.0.0.
https://doi.org/10.5281/zenodo.25050927

## Commands for prepare & publish

Validate the `CITATION.cff` in this folder:

    cffconvert --validate 2>&1 | less

Create the archive for upload:

    zip -r RefMat-BAM-N011-PE-data-v1.0.0.zip data* 20* DLS_* README.md LICENSE CITATION.cff
