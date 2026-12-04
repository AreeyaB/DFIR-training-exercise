# DFIR Training Exercises

This repository collects the digital forensics training exercises I have worked through. Each exercise has my analysis notes, a forensic report and the supporting exhibits.

All exercises use publicly available training datasets. **No real case data is included.**

## Exercises

| ID | Exercise | Platform | Tools | Status |
|---|---|---|---|---|
| [TE001-2026-MP](TE001-2026-MP/) | MaxPowers C Drive — disk image analysis | Windows | FTK | Report in progress |

## Repository Structure

```
TE###-YYYY-XX/
├── EvidenceFiles/   Evidence source, file names and hash values (image files are not stored here)
├── Documents/       Forensic report and analysis notes
└── ExhibitFiles/    Screenshots and exported artifacts referenced in the report
```

## Naming Conventions

**Exercise ID — `TE###-YYYY-XX`**

- `TE###`: running exercise number
- `YYYY`: year the exercise was done
- `XX`: short code for the exercise (e.g. `MP` = MaxPowers)

**Evidence Number — `EV###-HD#`**

- `EV###`: a physical evidence item or device
- `HD#`: hard disk number within that item. The suffix is kept even when the item has only one disk.

## Evidence Files

Forensic images are not uploaded to this repository. They are too large for GitHub, and some training datasets do not allow redistribution. Each exercise's `EvidenceFiles/README.md` lists where the image comes from and its hash values, so the analysis can be reproduced against the same evidence.

## Author

**Areeya B.**

<!-- Add LinkedIn / email here if you want employers to contact you -->
