# Using Basal Attributes to Identify Key Properties of Emerging Technologies to Increase Their Acceptance

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25040961.svg)](https://doi.org/10.5281/zenodo.25040961)

by Julius Fenn, Paul Sölder, Lukas Königs, Lisa Reuter, Michael Gorki, Stefan Conrad, Olga Speck, Louisa Estadieu, Philipp Höfele, Martin Möller, Andrea Kiesel

---

This repository provides the open **study files, materials and analysis pipelines** accompanying the article.

Anticipating societal acceptance of emerging technologies is critical to steering innovation *before* prototypes exist (cf. the *Collingridge Dilemma*). We introduce a three-part methodology to evaluate public acceptance of novel material systems at the pre-prototype stage by identifying and assessing **basal attributes**: adjectives or short phrases (e.g., *sustainable*, *self-repairing*, *energy-generating*, *bio-inspired*) that describe fundamental properties and functionalities of a technology. As a use case, the approach was applied to material systems developed in the Cluster of Excellence [*liv*MatS](https://www.livmats.uni-freiburg.de/) ("Living, Adaptive and Energy-autonomous Materials Systems") at the University of Freiburg.

![Three-part study design](Materials/Figure%20study%20design/Study_Design.png)

## Methodology

The links below point to the analysis folders of each part:

- [Part I](https://github.com/FennStatistics/Article_BasalAttributes/tree/main/Analyses/part_I) – **Creating a final list of 32 basal attributes.** Starting from 435 attributes identified in 14 guided expert interviews, the list was reduced by independent raters, rated for relevance by 21 experts in a workshop (world café format), and cross-checked by automatically scanning *liv*MatS publications (web scraping in R, adjective extraction with spaCy in Python).
- [Part II](https://github.com/FennStatistics/Article_BasalAttributes/tree/main/Analyses/part_II) – **Clustering basal attributes.** Laypersons (*N* = 169 after exclusions) connected and emotionally evaluated the 32 attributes in Cognitive-Affective Maps (CAMs) using our [Cognitive-Affective Map Tools](https://drawyourminds.de). Community detection on the aggregated network (Leiden algorithm with modularity pruning; robustness checks with a stochastic block model, ensemble clustering and Infomap) revealed six attribute clusters.
- [Part III](https://github.com/FennStatistics/Article_BasalAttributes/tree/main/Analyses/part_III) – **Creating and evaluating scenario texts.** Initial texts were generated with the reasoning LLM [deepseek-ai/DeepSeek-R1](https://huggingface.co/deepseek-ai/DeepSeek-R1) by systematically combining pairs of attribute clusters, then written up by a domain expert into six scenarios of a hypothetical building facade system ("Bio-Smart"). Laypersons (*N* = 298) rated each scenario for usefulness, trustworthiness, intention to use and emotional response (repeated-measures ANOVA, linear mixed model, latent profile analysis).

The methodology explored two central questions regarding emerging technologies:
- Which basal attributes are mentally connected by laypersons, thereby forming clusters, and how are these clusters emotionally evaluated?
- Which combinations of clusters of basal attributes most strongly predict the acceptance of future technologies?

## Key Findings

- Six clusters of basal attributes were identified: (1) responsiveness and intelligence, (2) longevity, (3) negatively rated attributes, (4) environmental compatibility and sustainability, (5) energy-related, and (6) relation to biological models.
- The sustainability and longevity clusters were rated most positively. Bio-inspired attributes ("bio-inspired", "life-like", "insect-like") formed a separate cluster with comparatively low emotional ratings.
- The scenario combining durability and sustainability (clusters 2 + 4) received the highest acceptance. The scenario combining negative and bio-inspired attributes (clusters 3 + 6) received the lowest. The rank order of the scenario ratings matched the order predicted from the cluster means in Part II.
- A latent profile analysis identified four subgroups of raters with distinct response patterns, which differed in their affinity for technology interaction.

## Folders
- [Online Study Files](https://github.com/FennStatistics/Article_BasalAttributes/tree/main/Online%20Study%20Files) - Contains the online study files, which were set up using [lab.js](https://lab.js.org/) and hosted on a JATOS server.
- [Analyses](https://github.com/FennStatistics/Article_BasalAttributes/tree/main/Analyses) - Contains the analysis files, separated by study part (R / Quarto documents and Python / Jupyter notebooks).
- [Materials](https://github.com/FennStatistics/Article_BasalAttributes/tree/main/Materials) - Contains supplementary materials, e.g.:
  - [Figure of the study design](https://github.com/FennStatistics/Article_BasalAttributes/tree/main/Materials/Figure%20study%20design)
  - [Aggregated CAM with identified clusters (PDF to zoom in)](https://github.com/FennStatistics/Article_BasalAttributes/blob/main/Materials/part_II_aggregatedCAMs/aggregatedCAM_Leiden.pdf)
  - [Final scenario texts of Part III](https://github.com/FennStatistics/Article_BasalAttributes/blob/main/Materials/part_III_textualDescriptions/text%20house%20facade.pdf)


Folder-level notes: [Analyses/readme.md](Analyses/readme.md), [Materials/readme.md](Materials/readme.md), [Online Study Files/readme.md](Online%20Study%20Files/readme.md), and the readmes of the single parts ([Part I](Analyses/part_I/readme.md), [Part II](Analyses/part_II/readme.md), [Part III](Analyses/part_III/readme.md)).


## Citation

If you use these materials or analyses, please cite the article as follows:

```text
Fenn, J., Sölder, P., Königs, L., Reuter, L., Gorki, M., Conrad, S., Speck, O.,
Estadieu, L., Höfele, P., Möller, M., & Kiesel, A. (2026).
Using basal attributes to identify key properties of emerging technologies
to increase their acceptance [Manuscript submitted for publication].
```

BibTeX:

```bibtex
@unpublished{fenn2026basal,
  author = {Fenn, Julius and S{\"o}lder, Paul and K{\"o}nigs, Lukas and Reuter, Lisa and Gorki, Michael and Conrad, Stefan and Speck, Olga and Estadieu, Louisa and H{\"o}fele, Philipp and M{\"o}ller, Martin and Kiesel, Andrea},
  title  = {Using Basal Attributes to Identify Key Properties of Emerging Technologies to Increase Their Acceptance},
  note   = {Manuscript submitted for publication},
  year   = {2026},
  url    = {https://github.com/FennStatistics/Article_BasalAttributes}
}
```

To cite the data, materials and code (archived on Zenodo; the concept DOI [10.5281/zenodo.25040961](https://doi.org/10.5281/zenodo.25040961) always resolves to the latest version):

```text
Fenn, J., Sölder, P., Königs, L., Reuter, L., Gorki, M., Conrad, S., Estadieu, L.,
Höfele, P., Möller, M., & Kiesel, A. (2026). Data, materials and analysis code for:
Using basal attributes to identify key properties of emerging technologies to increase
their acceptance (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25040962
```


## Funding

This research was funded by the Deutsche Forschungsgemeinschaft (DFG, German Research Foundation) under Germany’s Excellence Strategy – EXC 2193/1 – 390951807.


## License

All data, materials, and code in this repository are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0, see [LICENSE](LICENSE) and https://creativecommons.org/licenses/by/4.0/).


## Contact Information

For any inquiries or questions regarding this repository, the materials or the software, please contact Julius Fenn ([julius.fenn@psychologie.uni-freiburg.de](mailto:julius.fenn@psychologie.uni-freiburg.de)).
