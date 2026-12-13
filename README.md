# CrownRoute — Box-Supervised Instance Segmentation of Litchi Tree Crowns

[简体中文](README_zh.md)

This is the code accompanying the CrownRoute paper on instance segmentation of individual litchi tree crowns in UAV RGB imagery. A bounding box is quick to draw, but it can enclose parts of a neighboring crown or the orchard floor. Training a segmentation model requires a separate mask for each tree. CrownRoute uses the box and the image to decide how to build that mask.

[Run the CPU example](#build-supervision-on-a-cpu) · [Student training and evaluation](#train-and-evaluate-the-student) · [Recompute the trajectory metrics](#recompute-the-tsu-endpoints)

## From one box to one training target

These UAV images show two litchi trees from Figure 5 of the paper. Follow each row from the yellow box to the selected candidate and then to the mask used for training.

| Route | RGB patch + box | FastSAM candidate | CrownRoute mask |
| :--- | :---: | :---: | :---: |
| **Route I<br>Refine** | ![Crown beside a red path](docs/figures/orchard/refine-path-box.png) | ![Candidate follows most of the crown edge](docs/figures/orchard/refine-path-candidate.png) | ![Refined mask follows the boxed crown](docs/figures/orchard/refine-path-output.png) |
| **Route II<br>Rebuild** | ![Target crown in the upper part of the patch](docs/figures/orchard/rebuild-overlap-box.png) | ![Candidate spills onto the lower tree](docs/figures/orchard/rebuild-overlap-candidate.png) | ![Reconstructed mask stays within the upper box](docs/figures/orchard/rebuild-overlap-output.png) |

**Route I** keeps the outline of the tree beside the red path and adjusts its edges. **Route II** handles a different problem. The candidate includes foliage from the tree below the box, so CrownRoute rebuilds the mask from the RGB pixels inside the box.

<details>
<summary>Two more route examples and a reconstruction excluded from training</summary>

| Route | RGB patch + box | FastSAM candidate | CrownRoute mask |
| :--- | :---: | :---: | :---: |
| **Route I<br>Refine** | ![Crown at the left edge](docs/figures/orchard/refine-edge-box.png) | ![Candidate beside the dark roof](docs/figures/orchard/refine-edge-candidate.png) | ![Refined crown at the edge](docs/figures/orchard/refine-edge-output.png) |
| **Route II<br>Rebuild** | ![Target at the upper left](docs/figures/orchard/rebuild-fragment-box.png) | ![Small isolated candidate](docs/figures/orchard/rebuild-fragment-candidate.png) | ![Mask reconstructed from RGB and box](docs/figures/orchard/rebuild-fragment-output.png) |

In Figure 2, example C produces the orange mask below. The record fails the admission rule and is excluded from standard training (Final-C).

| RGB patch + box | Reconstruction excluded from training |
| :---: | :---: |
| ![Crown by the roof in the upper right](docs/figures/orchard/excluded-box.png) | ![Orange overlay of the unadmitted reconstruction](docs/figures/orchard/excluded-output.png) |

</details>

FastSAM-s generates a pool of candidates once per image patch. Each annotated box selects a candidate independently. CrownRoute checks the refinement route first, using the association score, box overlap and fraction of the candidate inside the box.

| Candidate state | What CrownRoute does | Use in student training |
| --- | --- | --- |
| Reliable match | **Route I** refines the candidate and normalizes its mask. | **Final-A** enters the standard set. |
| Difficult match eligible for reconstruction | **Route II** builds a mask from RGB and the box, applies the same normalization, and checks a fixed admission rule using features saved at association. | An admitted mask enters as **Final-B**. |
| No valid candidate, no eligible route, or failed admission | The standard builder sets the record aside. | **Final-C** is excluded from the standard set. |

The paper's standard set has **4,778 Final-A + 2,079 Final-B = 6,857 training records**. Each record supplies an RGB patch, an instance mask and a box derived from that mask to a Mask R-CNN student. Several records can come from the same patch. [Construction rules and input format](docs/c1-sources.md)

## When the candidate misses the tree

The first candidate below joins two crowns across a path. The second picks up only a small part of the tree. These examples from Figure 1 use **yellow** for the weak box, **cyan** for the candidate and **green** for the constructed mask.

| Case | RGB patch + box | FastSAM candidate | CrownRoute mask |
| :--- | :---: | :---: | :---: |
| **Neighboring<br>crown** | ![Box marks the upper crown](docs/figures/orchard/adjacent-box.png) | ![Candidate joins two crowns across a path](docs/figures/orchard/adjacent-candidate.png) | ![Constructed mask covers the upper crown](docs/figures/orchard/adjacent-output.png) |
| **Low<br>coverage** | ![Crown between blue roofs](docs/figures/orchard/undercoverage-box.png) | ![Tiny candidate near the bottom of the box](docs/figures/orchard/undercoverage-candidate.png) | ![Mask spans more of the boxed canopy](docs/figures/orchard/undercoverage-output.png) |

<details>
<summary>Four more cases from Figure 1 · background, irregular crowns, roofs and narrow structures</summary>

| Case | RGB patch + box | FastSAM candidate | CrownRoute mask |
| :--- | :---: | :---: | :---: |
| **Background<br>interference** | ![Tree next to a path](docs/figures/orchard/background-box.png) | ![Candidate extends over the path](docs/figures/orchard/background-candidate.png) | ![Constructed crown mask within the box](docs/figures/orchard/background-output.png) |
| **Irregular<br>crown** | ![Irregular canopy at the edge](docs/figures/orchard/irregular-box.png) | ![Candidate covers a small central region](docs/figures/orchard/irregular-candidate.png) | ![Construction follows separated foliage](docs/figures/orchard/irregular-output.png) |
| **Roof<br>confusion** | ![Tree beside a white roof](docs/figures/orchard/roof-box.png) | ![Candidate follows the roof](docs/figures/orchard/roof-candidate.png) | ![Same-box construction shown for comparison](docs/figures/orchard/roof-output.png) |
| **Thin<br>structure** | ![Tree crossed by a narrow line](docs/figures/orchard/thin-structure-box.png) | ![Candidate follows a narrow line](docs/figures/orchard/thin-structure-candidate.png) | ![Constructed mask covers the tree](docs/figures/orchard/thin-structure-output.png) |

The roof example pairs a saved candidate with a construction for the same box from a separate run. The panels illustrate the difference in coverage.

</details>

## What changes when difficult candidates are reconstructed?

The paper's fixed-membership experiment (Figure 5 and Supplement S5) held the 6,857 tree instances and student protocol constant. It evaluated the best observed validation checkpoint in each run on 235 patches containing 888 manually annotated crowns. Changing the treatment of difficult candidates from continued refinement to RGB–box reconstruction raised mean Mask AP from **41.012 to 43.409 (+2.40 points)** across seeds 42, 43 and 44.

![Fixed-membership validation Mask AP, mean ± sample SD across three seeds: CrownRoute 43.409 ± 0.237, continued refinement 41.012 ± 0.854, candidate clipping 41.354 ± 0.652, uniform RGB–box reconstruction 38.887 ± 0.888.](docs/figures/fixed-members-en.png)

## Does a higher peak tell the whole story?

In a separate experiment, the authors trained the student on three supervision sets. The **standard** set contained 6,857 records. **Relaxing the boundary** added 1,152 recovered records (8,009 total). **Fixed-size replacement** swapped 1,152 Final-B records for those recoveries (6,857 total). Each run used 27,422 successful optimizer updates. The chart uses Supplementary Data S1. It shows all 47 validation observations per configuration, averaged across the three seeds at each update. [How the three sets were assembled](docs/c2-configurations.md)

![Observed validation Mask AP against successful optimizer updates for the standard, relaxed-boundary and fixed-size sets. Each point averages seeds 42, 43 and 44.](docs/figures/training-curves-en.png)

For the prespecified fixed-size swap, normalized area under the validation curve (**nAUC**) rose by **1.276 AP points** and the mean over the final quarter of training (**Late**) rose by **1.034** relative to standard. Both improved in all three seeds. In seed 44, the peak **fell by 0.995** points while nAUC **rose by 1.144**. The temporal supervision utility (TSU) analysis reads the saved validation trajectory after training. [TSU calculation](tsu/summarize.py)

For orchard inventory, a separate system comparison (Table 6) counted trees per patch at a detection confidence threshold of 0.50. Adding reconstructed supervision to Final-A reduced mean absolute count error from **1.626 to 1.428 trees per patch**. Matched coverage rose from 54.73% to 59.12%, while precision fell from 88.10% to 85.88%. [Inventory evaluation](docs/student-and-tsu.md)

## Build supervision on a CPU

The CPU example was tested with Python 3.12. From the repository root, use two fresh directory names to generate synthetic image patches, boxes and candidate masks locally.

```sh
python -m pip install -r configs/requirements-c1.txt
python -m scripts.make_c1_demo demo-input
python -m scripts.build_supervision --manifest demo-input/patches.json --output demo-output
python -m unittest discover -s tests -p test_c1.py
```

`demo-output/meta/route_outcomes.json` gives the outcome for each of five boxes. Two records enter the training split, one through each accepted route. To use your own images and weak boxes, supply a manifest and either a local FastSAM-s checkpoint or saved candidate masks. See the [input format, commands and construction sources](docs/c1-sources.md).

## Train and evaluate the student

| Paper analysis | Command to inspect from the repository root | Data or output |
| --- | --- | --- |
| C1 fixed-membership comparison | `python student/train_c1.py --help` | Eight epochs, original COCO initialization and a fixed validation reference |
| C2 standard and expanded configurations | `python student/train_c2.py --help` | Frozen membership and 47 validation observations over 27,422 successful updates |
| C2 fixed-size replacement | `python student/train_fixed_n.py --help` | Matched record count and the same successful-update budget |
| Table 4 model comparison | `python student/evaluate_table4.py --help` | Official COCOeval on the saved predictions of each previously selected model |
| Table 6 orchard inventory | `python student/agricultural_metrics.py --help` for three-seed reports, or add `--inventory` to the Table 4 command for one run | Maximize total mask IoU per patch, then retain pairs with IoU ≥ 0.50. The primary confidence threshold is 0.50 |
| Training-time validation | `python student/evaluate.py --help` | Replay the project's final5b validation metric |

Exact C2 reproduction requires authorized access to the original images, frozen record fields and ordered membership, the corrected manual reference and the specified initialization. See [C2 configuration assembly](docs/c2-configurations.md) and [student environments, input formats and evaluation](docs/student-and-tsu.md). The latter distinguishes the two historical GPU environments from the CPU tools used for code checks.

With the student tools installed, `python student/smoke_cpu.py` checks data loading, a synthetic forward pass and perfect/empty predictions. `python student/smoke_matching.py` checks duplicate detections and an ambiguous two-crown example. These CPU checks exercise components; the paper's training results come from the archived runs.

For the uncertainty estimates in Supplementary Section S11, see the [bootstrap analysis guide](docs/s11-bootstrap.md).

## Recompute the TSU endpoints

Place the paper's supplementary CSVs in the current directory and run:

```sh
python tsu/summarize.py Supplementary_Data_S1_Trajectories.csv --verify Supplementary_Data_S2_Endpoints.csv
```

This command uses only the Python standard library. It calculates Peak, Top-5, normalized area under the trajectory, and Late for each run before summarizing the three seeds.

## Availability

This repository provides the source code, a synthetic CPU example and selected panels from Figures 1, 2 and 5 of the paper. The authors keep the manuscript, original imagery, annotations, complete supervision sets and model weights separately. See the [distribution scope and third-party notices](docs/distribution.md).

## License

The original CrownRoute code in this repository is licensed under the [MIT License](LICENSE), Copyright (c) 2026 Zhongqi Jiang.

Third-party software, pretrained models, and code carrying separate copyright notices remain subject to their respective licenses. See the [distribution and third-party notices](docs/distribution.md) for details.
