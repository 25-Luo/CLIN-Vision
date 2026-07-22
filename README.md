# CLIN-Vision for Multimodal Glaucoma Diagnosis

CLIN-Vision is a research project for glaucoma diagnosis from fundus photographs, optical coherence tomography (OCT) B-scan images, and structured clinical information. The accompanying manuscript is currently under review.

## Method Overview

CLIN-Vision is designed to account for case-dependent differences in the value of multimodal evidence. Its main contributions are:

- **Foundation-model visual representations:** An ophthalmic foundation model is fine-tuned to encode fundus and OCT inputs.
- **Cross-attention visual integration:** Fundus and OCT features are combined to form a unified visual representation.
- **Consistency-guided adaptive fusion:** The agreement between visual and clinical evidence guides sample-specific fusion weights, rather than applying the same fixed rule to every case.

## Data Sources

The internal multimodal cohort is derived from the [UK Biobank](https://www.ukbiobank.ac.uk/). UK Biobank data are controlled-access and require an approved application; they are not redistributed in this repository.

Public fundus datasets used for external evaluation include:

- [REFUGE Challenge](https://refuge.grand-challenge.org/)
- [RIM-ONE DL](https://github.com/miag-ull/rim-one-dl)
- [FIVES](https://doi.org/10.1038/s41597-022-01564-3)

Please review and comply with the access conditions, licences, and citation requirements of each dataset before use.

## Code Availability

This repository currently contains the project README and dependency manifest only. Core source code, trained weights, and experiment configurations will be released after the associated manuscript is accepted. Thank you for your patience.

## Citation

Citation details will be added after publication.
