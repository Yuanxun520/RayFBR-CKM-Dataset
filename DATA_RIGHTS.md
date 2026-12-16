# Data rights, attribution, and release checklist

**Local release candidate.** This folder is not itself a license grant. Do not apply a single open-source or open-data license to the whole folder. Assign the redistribution terms per component after review.

## RayFBR-CKM simulation subsets

The Xuzhou and Nanjing footprint and height data originate from **GlobalBuildingAtlas** by Xiao Xiang Zhu, Sining Chen, Fahong Zhang, Yilei Shi, and Yuanyuan Wang. See the [upstream dataset and licensing notices](https://github.com/zhu-xlab/GlobalBuildingAtlas). The upstream project distinguishes between footprint sources (including ODbL-governed data) and material supplied under CC BY-NC 4.0, including height/LoD1 data. Refer to the actual source layer and the upstream attribution instructions rather than assuming an unrestricted license for all layers.

The packaged geometry, masks, coarse maps and reference maps were generated from selected GlobalBuildingAtlas windows; they are not a general copy of the upstream tiles. Before distributing the geometry assets, derived geometry rasters, or CKM outputs, confirm the applicable terms for the specific source tile and the terms that apply to each transformed product. Retain the source citation, state the transformations (windowing, regridding, scene extrusion and radio-map simulation), and include any notices required by the applicable terms. If a product cannot be redistributed, keep it in the local archive and omit it from the public upload.

## Before uploading

- Confirm the final license and citation text with the dataset authors and upstream rights notices.
- Publish only the approved subset and regenerate the manifest/checksums if any files are withheld.
