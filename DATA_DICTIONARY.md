# Data dictionary

## Manifest and coordinate convention

- manifest.csv: one row per data archive. **subset**, **city**, **frame_id** and **split** identify its experiment and scene. **antenna_configuration**, **frequency_hz**, **ray_budget** and **variant** identify the setup. An empty ray budget means not applicable or given by the specific prior protocol, not zero. **data_path**, **reference_path** and **geometry_path** are package-relative. An empty geometry path is expected when geometry inputs are embedded in that archive.
- metadata/simulation_scene_manifest.csv: one row per simulated city/scene. It includes the fixed split, scene coverage, projected CRS and bounding box, local transmitter location, and geometry location. Read frame_id as text.
- Simulation image rows run north to south, columns west to east; local metric scene origin is the southwest corner. A 1 m simulation cell at row r, column c (zero-based) is centered at local x = c + 0.5, y = 255.5 − r. The archived scene metadata record the receiver height and the transmitter's local position.

## Main 28 GHz benchmark

In simulation/main_28GHz/{city}/{frame_id}/:

| File or array | Description |
| --- | --- |
| multi_antenna.npz / single_antenna.npz | Both store inputs [B,6,256,256], reference_norm [B,256,256], reference_db [B,256,256] and joint_multipath_linear [B,256,256]. B is 8 or 1. The references are path gain (not received power including transmit power). |
| beam_angles_deg, codebook | Multi-antenna only. Actual steering parameters and complex codebook stored in archival beam order. Beam 5 corresponds to zero-based index 4. |
| has_rt_path | Single-antenna only; true for valid cells with nonzero resolved reference power. This is not the scoring mask. |
| geometry.npz | Shared simulation rasters. outdoor_mask and geometric_los_mask are Boolean. building_mask marks building cells; height_map_m is in meters and height_map_norm is normalized using the archived 80 m scale. tx_map marks the transmitter pixel. Auxiliary distance, relative-coordinate, edge and accessibility rasters retain their original values and names. |
| metadata.json, single_antenna_protocol.json, scene/ | Projected scene metadata, antenna/label protocol, and the prebuilt scene mesh and scene description. Scene XML references the meshes locally. |

All six-channel inputs preserve the model input order: **0 coarse CKM**, **1 analytical direct-path prior**, **2 joint reflection-plus-diffraction prior**, **3 geometric LoS**, **4 outdoor mask**, **5 normalized building height**. The analytical direct-path prior need not be zero at NLoS pixels; the LoS mask gates its addition to the coarse CKM. Normalized simulated gains clip (gain_dB + 160)/120 to [0,1]. Use outdoor_mask rather than a nonzero-gain test to select eligible cells.

### Main-comparison baseline priors

In simulation/main_comparison_baseline_priors/, the multi-antenna archive stores multipath_components_linear [8,2,H,W], with specular reflection on index 0 and diffraction on index 1; H and W are those of the stored RT raster. The single-antenna archive stores physical_inputs [1,7,256,256] in the native comparison order: coarse, direct, LoS, outdoor, normalized height, normalized reflection, normalized diffraction. The baseline prior protocol uses separate 12-million-sample component solves; these archives are not substitutes for the 1M-input pairs. Each manifest row also links to the corresponding reference and geometry.

## Simulation extensions

- **ray_budget:** coarse_norm [B,256,256] from the archived budget sweep (5000 launch plus up to 5000 diffraction samples for the first setting, scaled by budget at the other settings). References and masks come from the main benchmark via the manifest. Only the archived normalized coarse map is available per setting; this subset alone does not enable re-inference from all six channels for the four individual sweeps.
- **cross_band:** inputs [B,6,256,256], reference_norm [B,256,256], and multipath_components_linear [B,2,256,256] (reflection, diffraction). Shares the 28 GHz geometry, but not its labels.
- **geometry_robustness/rt_cases:** parts [8,2,256,256] (linear reflection, diffraction); valid and los [256,256] are the perturbed geometry masks; height_m stores perturbed height; tx_buried is the archived transmitter audit flag. clean1–clean3 are unperturbed replays, h±x applies a signed height error of x meters, and sxE/W/N/S translates footprints by x meters in that direction. Retain the clean geometry mask for scoring.
- **geometry_robustness/los_dropout.npz:** los [5,3,256,256] indexes the ordered seed and drop_percent arrays. Only positive LoS cells are removed, not added. Other inputs, including the coarse map, are obtained from clean1 for this experiment; 0% dropout uses clean1 without modification. The zero perturbation baseline for height and footprint experiments averages three replays, as recorded in metadata/experiments.json.
