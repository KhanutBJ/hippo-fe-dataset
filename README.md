# HIPPO 281-design finite-element numerical dataset

This public subset contains **281 verified 0.4 mm numerical summaries** for 93 de-identified HFValid femur cases. Each design has four simulated load/interface conditions, giving 1,124 rows. It contains **no CT images, patient records, third-party experimental figures, or physical test data**. No model training is included.

## Contents

- `whole_pore/0.4mm/Pat*/<design>.csv`: 281 raw per-design result files.
- `design_manifest.csv`: design, split, geometry and CSV digests, provider provenance, and frozen mesh-screen status.
- `quality_flags.csv`: residual-gate and mesh-sensitivity flags.
- `patient_splits_0p4mm.json`: original patient-level 65/14/14 train/validation/test split.
- `independent_audit.json`, `metric_profile.csv`, `table_crosscheck.json`: verification and metric summaries.
- `PAT062_STRICT_REFERENCE_PARITY.json`: separate strict CUDA parity for the three historical Pat062 designs.
- `SHA256SUMS.txt`: per-file digests. The source 281-design checkpoint and its mirror both have SHA-256 `843b33e71195e71ff8bb53f46a5906a0dedbe969c9b6b491811add05200e1a58`.

The design families are 93 solid, 93 graded gyroid, 93 graded diamond, and two freeform designs. Conditions are 1800 N axial or oblique loading with compliant or stiff interface. The CSV `whole_pore` name means the **whole proximal-femur computational crop**, not an anatomical whole femur.

## Interpretation and limits

All 281 designs have four complete conditions, consistent patient/split/geometry hashes, and pass the original equilibrium checks (`elastic_residual` and `intact_elastic_residual` ≤ `1e-6`, force balance ≤ `0.03 N`, intact work error ≤ `0.01 N mm`). A later GPU criterion required residual < `1.5e-9`; 253 rows from 123 earlier-checkpoint designs exceed that later threshold, with a maximum of `2.0561e-9`. Three of those designs have separate strict Pat062 reference proof; the rest do not. `quality_flags.csv` records this distinction.

The 2 mm to 0.4 mm comparison flags mesh-sensitive results: 10 of 93 patients changed their simulated shielding winner, and 83 of 192 comparable design pairs reversed shielding order. There are no independent 0.2 mm solutions. `connected_fraction` is always 1, while `area_fraction_motion_over_150` is always 0, so these columns provide no predictive variation.

The CT source cohort consists of women over 55 scanned for contralateral hip arthroplasty planning. These are **simulation labels**, with prescribed loads and a fixed HU-to-modulus law. They have not been validated against matched physical stem tests or clinical outcomes. A lower numerical residual does not establish clinical accuracy or mesh-independent rankings. Use patient-grouped splits and report performance separately for mesh-sensitive designs.

## Source and attribution

Derived from [HFValid v3](https://amsacta.unibo.it/id/eprint/8431/), Aldieri A, La Mattina AA, Szyszko JA, Baruffaldi F, Viceconti M (2025), University of Bologna, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes include proximal cropping, generated implant geometries, and finite-element simulation. The source CTs and masks are **not** redistributed here; obtain them from the original repository and follow its license.

This release contains the verified numerical subset. The local comprehensive archive also contains source CT-derived geometry and separately gathered physical-evidence files; those files are excluded from this public package. This repo makes no claim that those external experiments validate the generated implants.

## Validation follow-up

See [the follow-up audit](validation/README.md) for verified strict CUDA reruns, the first 0.2 mm geometry and memory checks, and the measured-load comparison.
