# Provenance & Integrity Record

Every PDF in `monographs/` is byte-identical to the file published inside its Zenodo deposit.
Hashes below were computed locally and cross-verified against a fresh download from the Zenodo
record before this repository was staged. Monograph #05 V1.4 was published on 2026-12-26 and its
row was confirmed against the Zenodo record (MD5 `bca34ca4e68b55464edc6ee805467197`, 251,097 bytes)
and a fresh download of the deposited file.

| # | Local file | Zenodo record | SHA-256 | Bytes | Verified |
|---|---|---|---|---|---|
| 01 | `01-stcc-loop-trademark-and-provenance-monograph-v5.pdf` | [10.5281/zenodo.25137986](https://doi.org/10.5281/zenodo.25137986) | `eb561dc715dc103ef6a234916ce243b094132e851b90c09e1448b56a3c91ef97` | 375,923 | identical |
| 02 | `02-true-dual-engine-autonomous-project-management-model-v5.pdf` | [10.5281/zenodo.25138177](https://doi.org/10.5281/zenodo.25138177) | `34e5dfaaadbf1e73c66c8ae9afd61f5ae282ef45f9ee5c2cc319b5550df61bcb` | 438,459 | identical |
| 03 | `03-self-reinforcing-dual-engine-crm-architecture-v4.pdf` | [10.5281/zenodo.25138283](https://doi.org/10.5281/zenodo.25138283) | `ab38b65cd74364d83d81233d3b049537531dbd268cf797b8d2da98e12cec93f2` | 259,427 | identical |
| 05 | `05-7-north-star-documents-dual-dimension-mop-kernel-v1.4.pdf` | [10.5281/zenodo.25639588](https://doi.org/10.5281/zenodo.25639588) | `a5682c4b45034c2ff740b7fc241b22f488d1a5d5f5f61b50d0420d70ea1ab85f` | 251,097 | identical |

## Concept DOIs (version-independent)

| # | Concept DOI | Use when citing the monograph irrespective of version |
|---|---|---|
| 01 | [10.5281/zenodo.25137985](https://doi.org/10.5281/zenodo.25137985) | J. Lokman's STCC Loop — Trademark & Provenance |
| 02 | [10.5281/zenodo.25138176](https://doi.org/10.5281/zenodo.25138176) | True Dual-Engine Autonomous Project Management Model |
| 03 | [10.5281/zenodo.25138282](https://doi.org/10.5281/zenodo.25138282) | Self-Reinforcing Dual-Engine CRM Architecture |
| 05 | [10.5281/zenodo.25639587](https://doi.org/10.5281/zenodo.25639587) | The 7 North Star Documents & Dual-Dimension MoP Kernel |

## How to verify a file yourself

```bash
sha256sum monographs/*.pdf
```

Compare against the table above, or against the `CheckSum` published by Zenodo:

```bash
curl -s "https://zenodo.org/records/<record-id>/files/<filename>?download=1" | sha256sum
```

## Deposit facts (as published on Zenodo)

| Field | Value |
|---|---|
| Creator | Lokman, James |
| ORCID | [0009-0006-9131-6546](https://orcid.org/0009-0006-9131-6546) |
| Imprint | Lotmini Research, Hong Kong SAR China |
| Resource type | Publication · **Preprint** (subtype — series parity with #01–#03) |
| License | CC BY 4.0 |
| Deposit dates | 2026-12-12 (#01, #02) · 2026-12-13 (#03) · 2026-12-26 (#05) |
