# FSL for Brain Segmentation in CT Scans

This is an FSL-based pipeline of Bash scripts, which orients, smooths, and segments CT images of the human brain. The pipeline consists of 3 steps, each with their own Bash script:
1. CT preprocessing
2. CT segmentation (for which there are two scripts to choose from with different thresholds)
3. calculate stats (volume, mean intensity, etc.)

If you use this work in your research please cite: "Knittel JJ, Hoskin JL, Hoyt DJ, Abdo JA, Foldes EL, McElvogue MM, Oliver CM, Keesler DA, Fife TD, Barranco FD, Smith KA, McComb JG, Borzage MT, King KS. Automated Detection of Normal Pressure Hydrocephalus Using CT Imaging for Calculating the Ventricle-to-Subarachnoid Volume Ratio. AJNR Am J Neuroradiol. 2025 Jan 8;46(1):141-146. doi: 10.3174/ajnr.A8451. PubMed PMID: 39746816; PubMed Central PMCID: PMC11735426."

## Authors

* Emily Foldes (emily.foldes@barrowneuro.org)
* Jacob Knittel (jacobknittle@creighton.edu)
* Dr. Kevin King (kking@sniweb.net)
* SNI Imaging Lab

## Requirements

- [FSL (FMRIB Software Library)](https://fsl.fmrib.ox.ac.uk/fsl/docs/#/install/index)
- Bash shell
- `iso.sh` script ([from Dianne Patterson](https://bitbucket.org/dpat/tools/raw/master/LIBRARY/iso.sh))
- an [FSL license](https://fsl.fmrib.ox.ac.uk/fsl/docs/#/license) (free)

## Usage

Run the scripts in this order, giving your CT image folder each time (no editing of the scripts is needed):
```
bash ct_preprocess.sh /path/to/your/CT-images
bash ct_segmentation.sh /path/to/your/CT-images      # OR ct_segmentation_t24.sh
bash save_fslstats_to_ID_list.sh /path/to/your/CT-images [output_folder] [output_name]
```
If you leave out the folder, the script asks for it. The stats script's output folder defaults to the image folder and its file name to `ct_vsr_fslstats`.

## Setup

1. Make sure you have a Bash shell. Mac OS and Linux have Bash pre-installed. Windows users can get Bash through the [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install).
2. Install [FSL](https://fsl.fmrib.ox.ac.uk/fsl/docs/#/install/index)
3. Acquire Dianne Patterson's `iso.sh` script ([linked here](https://bitbucket.org/dpat/tools/raw/master/LIBRARY/iso.sh))
4. Nothing in the scripts needs editing: each takes the image folder as its first argument (or asks for it) and stops with a usage message if the folder does not exist. The segmentation scripts look for atlases in the `atlases/` folder next to them; edit `atlas_dir` only if you keep the atlases elsewhere.
5. Create the following folders under `image_dir` and put your NIfTI files in `raw_input/`:
```
image_dir/
├── raw_input/             # Step 1 input: NIfTI files named <4-digit ID>bwct*.nii.gz
├── restore/               # Step 1 output = Step 2 input (bias-corrected brain, CSF masks)
├── smooth/                # Step 1 smoothed images
├── work/                  # Intermediate files
├── omat/                  # Transformation matrices
├── interim_vent/          # Intermediate ventricle images
├── suptentcsf/            # Supratentorial / subarachnoid CSF (ct_segmentation_t24.sh writes *_t24 folders)
├── cluster/               # Lateral ventricle cluster analysis
├── thirdvent/             # Third ventricle
├── stdorient/             # Final ventricle images in standard orientation
└── ID_lists/              # Step 3: a .csv with "ID" in its name; columns ID,Group,Gender,Age
```

## Input images

- Step 1 processes only files whose names contain `bwct` (for example `1234bwct.nii.gz`); the first 4 characters are used as the subject ID.
- The published study used noncontrast head CT with 1.2-mm thin slices reconstructed with the high spatial frequency (bone) algorithm, converted from DICOM with MRIcroGL v1.2.20220720 (dcm2niix). Other inputs (soft-tissue kernel, 5-mm slices) change the VSR scale and need the `find` pattern in `ct_preprocess.sh` edited.
- For gantry-tilted scans, use the tilt-corrected NIfTI (`*_Tilt_*`) that dcm2niix writes.

## Versions

- **v1.1 (2026-12-18):** documentation and usability fixes only; no processing step or threshold changed. The image folder is now a command-line argument (or the script asks for it), with an existence check, replacing the `#<<...>>` placeholders, which were not valid bash and two had typos; `atlas_dir` defaults to the repository `atlases/` folder in both segmentation scripts; this README now documents `raw_input/`, the `bwct` filename filter and the full folder layout. Each script header has a changelog.
- **v1.0:** commit `83f9599`, the version used for Knittel et al., AJNR 2025 (cited above). The paper used FSL (BET, FAST, FLIRT) but does not report the FSL version. The study was processed on the lab computer that has FSL 6.0.7.2 and 6.0.7.3 installed, so FSL 6.0.7.x is the best record of the version used.
- `atlases/sri24/suptent.nii` is an empty placeholder and is not used by the scripts (they use `atlases/suptent_ero.nii.gz`).

## License

This software involves three separate licenses:
* a [Creative Commons BY-NC-ND 4.0 license](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.en) for the shell scripts in this repository
* the license inherent to FSL (FMRIB Software Library), [which can be accessed here](https://fsl.fmrib.ox.ac.uk/fsl/docs/#/license)
* the SRI24 atlas license (`LICENSE_SRI24_ATLAS.md`)

Note: `atlases/pbmap_HU.nii.gz` is an adaptation of the SRI24 atlas (SRI24 template rescaled to CT Hounsfield units by K. King). As a derivative of SRI24, it is distributed under CC BY-SA 3.0 (`LICENSE_SRI24_ATLAS.md`), not under the CC BY-NC-ND license that covers the scripts.

## Citations

T. Rohlfing, N.M. Zahr, E.V. Sullivan, A. Pfefferbaum, "The SRI24
Multichannel Atlas of Normal Adult Human Brain Structure," Human
Brain Mapping, vol. 31, no. 5, pp. 798-819, 2010. http://dx.doi.org/10.1002/hbm.20906



