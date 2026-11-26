# Supplementary Material: Coding Protocol and Coded Eligibility Conditions

This repository contains the supplementary material for:

> N. Kitano, K. Hiramoto, and N. Koshizuka, "Bridging System Models and Citizen Needs: Extending Administrative Service Schemas with Dynamic Categories and Decision Rules," in *Proc. 2026 IEEE Int. Conf. Big Data (BigData)*, 2026.

It covers the 16 administrative services for single-parent families in Sapporo City, Japan, that the paper uses to evaluate representational coverage. The material includes:

- the list of services and the source URLs;
- the 94 condition units (90 eligibility conditions and 4 non-eligibility units) with their codings;
- the service-side tags and SKOS mappings;
- the draft dynamic categories;
- the coding protocol.

## Files

| File | Content | Paper |
|---|---|---|
| `PROTOCOL.md` | Coding protocol: definitions, decision rules, and boundary examples | Section V-A |
| `services.csv` | 16 services: ID, Japanese and English names, commonality, URL, access date | Section V-A |
| `condition_units.csv` | 94 condition units with codings on four dimensions | Table I, Table III, Section V-C |
| `service_tags.csv` | Service-side tags (CBF/CDS, LS, CN, CDN, CPS) and SKOS mapping to CDN | Table II |
| `summary.csv` | Aggregated counts and expressibility rates | Table I, Table III, Section V-C |
| `service_state_need.csv` | State × need description of each service with draft categories | Section V-D |
| `dynamic_categories.csv` | Draft state (RS01–RS11) and need (RN01–RN14) categories | Tables IV and V |

All CSV files are UTF-8 encoded (with BOM so that they open correctly in spreadsheet software). Japanese source text is kept alongside English summaries.

## Key figures

All figures can be reproduced from `condition_units.csv`, with class-E units excluded.

| Figure | Value |
|---|---|
| Eligibility conditions | 90 (of 94 condition units) |
| Class A / B / C / D | 10 (11%) / 15 (17%) / 16 (18%) / 49 (54%) |
| Expressible with the standard vocabulary (A + B + C) | 41 (46%) |
| Conditions involving persons other than the applicant | 48 (53%) |
| Conditions involving temporality | 42 (47%), of which 4 in class A |
| Conditions referring to needs | 0 |

## Notes

- **Source pages.** Pages were accessed on October 10, 2026, and may have changed since then. The `text_ja` column records what was read.
- **Coding.** Decomposition and coding were performed by the first author alone, following `PROTOCOL.md`.
- **Category codes.** Codes refer to the Municipal Standard Open Data Set "Administrative Service Information" (Definition Document B, as of Aug. 1, 2026), published by the Digital Agency of Japan. English glosses of code labels in parentheses are informal translations by the authors.
- **Draft categories.** The draft dynamic categories are proposals derived from the same data. They have not been validated.

## License

The data and documentation in this repository are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). When using them, please cite the paper above.

## Contact

Naho Kitano, Interfaculty Initiative in Information Studies, The University of Tokyo
