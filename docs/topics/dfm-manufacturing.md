# DFM and assembly optimization

[Back to README](../../README.md) · [Catalog table](#catalog) · [Paper cards](#paper-cards)

18 papers are assigned to this primary topic; 54 PCB-core papers carry it as a primary or additional tag. Detailed fields come from `data/papers.json`; `not_reported` means that the accessible evidence does not state the field. Not reported does not mean absent.

## Catalog

| Year | Paper | Venue | Code | Evidence |
|---:|---|---|---|---|
| 2026 | [AI-Assisted Thermal Response Classification of PCB Materials for Energy-Efficient Femtosecond Laser Processing: A Simulation-Based Study](#ai-assisted-thermal-response-classification-of-pcb-materials-for-energy-efficient-femtosecond-laser-processing-a-simulation-based-study) | Gazi University Journal of Science Part A: Engineering and Innovation | not found | abstract |
| 2026 | [AI-Driven PCB Assembly Defect Detection Using Hybrid Deep Learning Architectures](#ai-driven-pcb-assembly-defect-detection-using-hybrid-deep-learning-architectures) | International Conference on Agents and Artificial Intelligence | not found | abstract |
| 2026 | [Efficient Panelization of Non-convex PCB Modules Based on a Nested Bi-level Optimization Method](#efficient-panelization-of-non-convex-pcb-modules-based-on-a-nested-bi-level-optimization-method) | arXiv preprint arXiv:2612.15566 | not found | full-text |
| 2026 | [Feature-driven robust stochastic scheduling for printed circuit board assembly](#feature-driven-robust-stochastic-scheduling-for-printed-circuit-board-assembly) | European Journal of Operational Research | not reported | metadata-only |
| 2026 | [Improved Deep Learning-Driven PCB Defect Detection for Enhanced Manufacturing Quality](#improved-deep-learning-driven-pcb-defect-detection-for-enhanced-manufacturing-quality) | Journal of Engineering Science and Technology Review | not found | metadata-only |
| 2026 | [Intelligent Disassembly System for PCB Components Integrating Multimodal Large Language Model and Multi-Agent Framework](#intelligent-disassembly-system-for-pcb-components-integrating-multimodal-large-language-model-and-multi-agent-framework) | Processes | not found | abstract |
| 2026 | [Time-reliability optimization of multi-pass underfill dispensing sequences on printed circuit boards: a schedule-dependent reliability model solved by a multiset-permutation binary-addition-tree algorithm](#time-reliability-optimization-of-multi-pass-underfill-dispensing-sequences-on-printed-circuit-boards-a-schedule-dependent-reliability-model-solved-by-a-multiset-permutation-binary-addition-tree-algorithm) | arXiv preprint arXiv:2610.04186 | announced/unverified | abstract |
| 2025 | [DCD-Net: Dense Component Detection Network for Printed Circuit Board Assembly Inspection](#dcd-net-dense-component-detection-network-for-printed-circuit-board-assembly-inspection) | IEEE Access | announced/unverified | abstract |
| 2025 | [Optimizing Stencil Printing Parameters for Multiple Quality Characteristics and Diverse Packages Using a Hybrid Neural Network and Linear Programming Approach](#optimizing-stencil-printing-parameters-for-multiple-quality-characteristics-and-diverse-packages-using-a-hybrid-neural-network-and-linear-programming-approach) | Soldering & Surface Mount Technology | not found | full-text |
| 2024 | [PCB Defect Classification with Data Augmentation-Based Ensemble Method for Sustainable Smart Manufacturing](#pcb-defect-classification-with-data-augmentation-based-ensemble-method-for-sustainable-smart-manufacturing) | Sustainability | not found | abstract |
| 2024 | [Printed circuit board and printed circuit board assembly methods for testing and visual inspection: a review](#printed-circuit-board-and-printed-circuit-board-assembly-methods-for-testing-and-visual-inspection-a-review) | Bulletin of Electrical Engineering and Informatics | not found | abstract |
| 2024 | [Review of Methods for PCB Panel Depanelization and Methods for Correct Assembly of Electronic Components on PCB Panels](#review-of-methods-for-pcb-panel-depanelization-and-methods-for-correct-assembly-of-electronic-components-on-pcb-panels) | Electronics | not found | abstract |
| 2024 | [SolDef_AI: An Open Source PCB Dataset for Mask R-CNN Defect Detection in Soldering Processes of Electronic Components](#soldefai-an-open-source-pcb-dataset-for-mask-r-cnn-defect-detection-in-soldering-processes-of-electronic-components) | Journal of Manufacturing and Materials Processing | announced/unverified | abstract |
| 2014 | [A low-cost PCB fabrication process](#a-low-cost-pcb-fabrication-process) | 2014 IEEE 64th Electronic Components and Technology Conference (ECTC) · **ECTC** | not reported | metadata-only |
| 2011 | [Deterministic test for the reproduction and detection of board-level functional failures](#deterministic-test-for-the-reproduction-and-detection-of-board-level-functional-failures) | 16th Asia and South Pacific Design Automation Conference (ASP-DAC 2011) · **ASP-DAC** | not found | abstract |
| 2010 | [Effects of PCB design variations on bend and ATC performance of lead-free solder joints](#effects-of-pcb-design-variations-on-bend-and-atc-performance-of-lead-free-solder-joints) | 2010 Proceedings 60th Electronic Components and Technology Conference (ECTC) · **ECTC** | not reported | metadata-only |
| 1989 | [MIOS: a flexible system for PCB manufacturing](#mios-a-flexible-system-for-pcb-manufacturing) | Proceedings of the 1989 26th ACM/IEEE conference on Design automation conference  - DAC '89 · **DAC** | not found | abstract |
| 1983 | [Integrated Computer Aided Design, Documentation and Manufacturing System for PCB Electronics](#integrated-computer-aided-design-documentation-and-manufacturing-system-for-pcb-electronics) | Design Automation Conference, Proceedings · **DAC** | not found | metadata-only |

## Paper cards

### AI-Assisted Thermal Response Classification of PCB Materials for Energy-Efficient Femtosecond Laser Processing: A Simulation-Based Study

- **Metadata:** 2026 · Gazi University Journal of Science Part A: Engineering and Innovation · Yusuf Özel, Mohamedou Mohamedhen Vall, Muhammed Ali Yıldırım, Hümeyra Şevval Balcı, Furkan Balcı, Hakki Alparslan Ilgın · [paper](https://doi.org/10.54287/gujsa.1953596)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`, `thermal-reliability`, `ai-eda`
- **Code:** not_found: No public implementation was verified from the cited sources.
- **Dataset or data source:** `reported_in_abstract`: ANSYS simulations produce thermal images for six materials including copper and FR-4.
- **Application scenario:** Selection of laser fluence for machining different PCB materials.
- **Problem addressed:** `reported_in_abstract`: Classifies simulated thermal responses to adjust femtosecond laser energy by material.
- **Final evaluation:** `reported_in_abstract`: Three-fold validation yielded 95.24% accuracy on the original images. The estimated 47.48% fluence reduction is a simulation result. Metrics: accuracy, F1, estimated fluence reduction.
- **Baselines:** `named_in_abstract`: fixed fluence of 0.40 J/cm²
- **Evidence boundary:** `abstract`; checked on 2026-12-23.

### AI-Driven PCB Assembly Defect Detection Using Hybrid Deep Learning Architectures

- **Metadata:** 2026 · International Conference on Agents and Artificial Intelligence · Mustafa Yasin Erten · [paper](https://doi.org/10.5220/0013856700004052)
- **Scope and topics:** `pcb-core` · `thermal-reliability`, `dfm-manufacturing`, `testing-inspection`, `ai-eda`
- **Code:** not_found: No verified public code repository was found.
- **Dataset or data source:** `reported_in_abstract`: The abstract mentions a dataset, benchmark, or real, industrial, or simulated data; only names that can be identified are retained.
- **Application scenario:** DFM and assembly optimization.
- **Problem addressed:** `not_reported_in_accessible_source`: The accessible metadata or abstract does not report this field.
- **Final evaluation:** `reported_in_abstract`: The abstract reports an experiment or evaluation; the metric field lists only items explicitly mentioned in the abstract. Metrics: accuracy.
- **Baselines:** `not_reported_in_accessible_source`: The accessible metadata or abstract does not list a baseline.
- **Evidence boundary:** `abstract`; checked on 2026-08-11.

### Efficient Panelization of Non-convex PCB Modules Based on a Nested Bi-level Optimization Method

- **Metadata:** 2026 · arXiv preprint arXiv:2612.15566 · Yuhang Liu, Ning Xu, Yu Chen · [paper](https://arxiv.org/abs/2612.15566)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`, `placement`
- **Code:** not_found: No public implementation was verified from the cited sources.
- **Dataset or data source:** `reported_in_abstract`: Industrial cases supply the irregular packing benchmarks.
- **Application scenario:** Panelization of irregular PCB outlines for fabrication.
- **Problem addressed:** `reported_in_abstract`: DE-DCILS searches board orientations and packing patterns to increase panel utilization.
- **Final evaluation:** `reported_in_abstract`: The authors compare utilization and runtime across panel settings and report improved packing on the selected benchmarks. Metrics: panel utilization, runtime.
- **Baselines:** `named`: DTM, NDTM, NFP-SADE, Jaguars, Sparrow
- **Evidence boundary:** `full-text`; checked on 2026-12-23.

### Feature-driven robust stochastic scheduling for printed circuit board assembly

- **Metadata:** 2026 · European Journal of Operational Research · Jiazhen Huo, Zhisheng Chen, Feifeng Zheng, Ming Liu · [paper](https://doi.org/10.1016/j.ejor.2026.02.001)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`
- **Code:** not_reported_in_accessible_source: Crossref metadata does not provide an abstract or public code URL.
- **Dataset or data source:** `not_reported_in_accessible_source`: Dataset details are not reported in the accessible Crossref metadata.
- **Application scenario:** Feature-driven robust stochastic scheduling for printed circuit board assembly lines.
- **Problem addressed:** `not_reported_in_accessible_source`: Full problem formulation is not reported in the accessible metadata beyond title-level robust stochastic PCB assembly scheduling.
- **Final evaluation:** `not_reported_in_accessible_source`: Evaluation details are not reported in the accessible Crossref metadata. Metrics: not explicitly listed in the accessible sources.
- **Baselines:** `not_reported_in_accessible_source`: Baselines are not reported in the accessible Crossref metadata.
- **Evidence boundary:** `metadata-only`; checked on 2026-11-26.

### Improved Deep Learning-Driven PCB Defect Detection for Enhanced Manufacturing Quality

- **Metadata:** 2026 · Journal of Engineering Science and Technology Review · Shengran Pan, Lingfu Kong · [paper](https://doi.org/10.25103/jestr.192.24)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`, `testing-inspection`, `ai-eda`
- **Code:** not_found: No public code repository was found in the sources checked.
- **Dataset or data source:** `not_reported_in_accessible_source`: The accessible metadata do not report a dataset or data source.
- **Application scenario:** DFM and assembly optimization.
- **Problem addressed:** `not_reported_in_accessible_source`: The accessible metadata do not report the specific problem statement.
- **Final evaluation:** `not_reported_in_accessible_source`: The accessible metadata do not report final tests, metrics, or numerical results. Metrics: not explicitly listed in the accessible sources.
- **Baselines:** `not_reported_in_accessible_source`: The accessible metadata do not list a baseline.
- **Evidence boundary:** `metadata-only`; checked on 2026-08-11.

### Intelligent Disassembly System for PCB Components Integrating Multimodal Large Language Model and Multi-Agent Framework

- **Metadata:** 2026 · Processes · Li Wang, Ouyang Liu, Huiying Weng, Xiang Chen, Anna Wang, Kexin Zhang · [paper](https://doi.org/10.3390/pr14020227)
- **Scope and topics:** `pcb-core` · `thermal-reliability`, `dfm-manufacturing`, `benchmarks-tools`, `ai-eda`
- **Code:** not_found: No verified public code repository was found.
- **Dataset or data source:** `not_reported_in_accessible_source`: The accessible metadata or abstract does not report this field.
- **Application scenario:** DFM and assembly optimization.
- **Problem addressed:** `reported_in_abstract`: The abstract describes the PCB design problem.
- **Final evaluation:** `reported_in_abstract`: The abstract reports an experiment or evaluation; the metric field lists only items explicitly mentioned in the abstract. Metrics: not explicitly listed in the accessible sources.
- **Baselines:** `reported_but_unnamed_in_abstract`: The abstract mentions a comparison but does not name the baseline.
- **Evidence boundary:** `abstract`; checked on 2026-08-11.

### Time-reliability optimization of multi-pass underfill dispensing sequences on printed circuit boards: a schedule-dependent reliability model solved by a multiset-permutation binary-addition-tree algorithm

- **Metadata:** 2026 · arXiv preprint arXiv:2610.04186 · Wei-Chang Yeh · [paper](https://arxiv.org/abs/2610.04186)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`, `thermal-reliability`
- **Code:** announced_or_mentioned_unverified: arXiv comment notes supplementary code and data accompany the journal submission and are available from the author, without a public URL.
- **Dataset or data source:** `reported_in_abstract`: BeagleBone Black benchmarks
- **Application scenario:** Multi-pass underfill dispensing sequence planning on printed circuit boards balancing cycle time, duration variance, and schedule-dependent process reliability.
- **Problem addressed:** `reported_in_abstract`: Formulates and exactly solves tri-objective multiset-permutation dispensing routing under hard- and soft-dwell policies using a binary-addition-tree algorithm with dominance pruning.
- **Final evaluation:** `reported_in_abstract`: Computes reference Pareto fronts on six instances (largest space 1.47e12 routes in 38 minutes on 20 CPU cores) and quantifies heuristic cost regret against exact fronts. Metrics: cycle time, duration variance, reliability, cost regret, runtime.
- **Baselines:** `named_in_abstract`: round-robin dispatch, NSGA-II, simplified swarm optimization
- **Evidence boundary:** `abstract`; checked on 2026-11-26.

### DCD-Net: Dense Component Detection Network for Printed Circuit Board Assembly Inspection

- **Metadata:** 2025 · IEEE Access · Qin Ling, Cui Kai, Wenyuan Zhang · [paper](https://doi.org/10.1109/access.2025.3629085)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`, `testing-inspection`, `ai-eda`
- **Code:** announced_or_mentioned_unverified: The abstract mentions an open resource, but no direct code URL was verified.
- **Dataset or data source:** `not_reported_in_accessible_source`: The accessible metadata or abstract does not report this field.
- **Application scenario:** DFM and assembly optimization.
- **Problem addressed:** `not_reported_in_accessible_source`: The accessible metadata or abstract does not report this field.
- **Final evaluation:** `reported_in_abstract`: The abstract reports an experiment or evaluation; the metric field lists only items explicitly mentioned in the abstract. Metrics: accuracy, precision, mAP.
- **Baselines:** `reported_but_unnamed_in_abstract`: The abstract mentions a comparison but does not name the baseline.
- **Evidence boundary:** `abstract`; checked on 2026-08-11.

### Optimizing Stencil Printing Parameters for Multiple Quality Characteristics and Diverse Packages Using a Hybrid Neural Network and Linear Programming Approach

- **Metadata:** 2025 · Soldering & Surface Mount Technology · Chuno-Chuan Lin, Tsung-Nan Tsai · [paper](https://doi.org/10.1108/SSMT-05-2025-0024)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`, `ai-eda`
- **Code:** not_found: No public implementation was verified.
- **Dataset or data source:** `industrial_process_data`: SMT stencil-printing production data
- **Application scenario:** Multi-quality-characteristic process optimization for SMT stencil printing.
- **Problem addressed:** `reported`: Uses a neural network model and linear programming to jointly optimize printing parameters for multiple package types.
- **Final evaluation:** `reported`: Reports an increase in yield from 99.35% to 99.5% and about 150 fewer defects per month. Metrics: yield, monthly defects.
- **Baselines:** `named`: existing production settings
- **Evidence boundary:** `full-text`; checked on 2026-08-11.

### PCB Defect Classification with Data Augmentation-Based Ensemble Method for Sustainable Smart Manufacturing

- **Metadata:** 2024 · Sustainability · Jaeseok Jang, Qing Tang, Hail Jung · [paper](https://doi.org/10.3390/su162310417)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`, `testing-inspection`, `benchmarks-tools`
- **Code:** not_found: No verified public code repository was found.
- **Dataset or data source:** `reported_in_abstract`: The abstract mentions a dataset, benchmark, or real, industrial, or simulated data; only names that can be identified are retained.
- **Application scenario:** DFM and assembly optimization.
- **Problem addressed:** `reported_in_abstract`: The abstract describes the PCB design problem.
- **Final evaluation:** `reported_in_abstract`: The abstract reports an experiment or evaluation; the metric field lists only items explicitly mentioned in the abstract. Metrics: accuracy.
- **Baselines:** `not_reported_in_accessible_source`: The accessible metadata or abstract does not list a baseline.
- **Evidence boundary:** `abstract`; checked on 2026-08-11.

### Printed circuit board and printed circuit board assembly methods for testing and visual inspection: a review

- **Metadata:** 2024 · Bulletin of Electrical Engineering and Informatics · Nikolay Petkov, Malinka Ivanova · [paper](https://doi.org/10.11591/eei.v13i4.7601)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`, `testing-inspection`, `benchmarks-tools`, `ai-eda`
- **Code:** not_found: No verified public code repository was found.
- **Dataset or data source:** `not_reported_in_accessible_source`: The accessible metadata or abstract does not report this field.
- **Application scenario:** DFM and assembly optimization.
- **Problem addressed:** `not_reported_in_accessible_source`: The accessible metadata or abstract does not report this field.
- **Final evaluation:** `reported_in_abstract`: The abstract reports an experiment or evaluation; the metric field lists only items explicitly mentioned in the abstract. Metrics: not explicitly listed in the accessible sources.
- **Baselines:** `not_reported_in_accessible_source`: The accessible metadata or abstract does not list a baseline.
- **Evidence boundary:** `abstract`; checked on 2026-08-11.

### Review of Methods for PCB Panel Depanelization and Methods for Correct Assembly of Electronic Components on PCB Panels

- **Metadata:** 2024 · Electronics · Mateusz Łyczek, Wojciech Skarka · [paper](https://doi.org/10.3390/electronics13071255)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`
- **Code:** not_found: No verified public code repository was found.
- **Dataset or data source:** `not_reported_in_accessible_source`: The accessible metadata or abstract does not report this field.
- **Application scenario:** DFM and assembly optimization.
- **Problem addressed:** `not_reported_in_accessible_source`: The accessible metadata or abstract does not report this field.
- **Final evaluation:** `not_reported_in_accessible_source`: The accessible metadata or abstract does not report this field. Metrics: not explicitly listed in the accessible sources.
- **Baselines:** `not_reported_in_accessible_source`: The accessible metadata or abstract does not list a baseline.
- **Evidence boundary:** `abstract`; checked on 2026-08-11.

### SolDef_AI: An Open Source PCB Dataset for Mask R-CNN Defect Detection in Soldering Processes of Electronic Components

- **Metadata:** 2024 · Journal of Manufacturing and Materials Processing · G. Fontana, Maurizio Calabrese, L. Agnusdei, G. Papadia, Antonio Del Prete · [paper](https://doi.org/10.3390/jmmp8030117)
- **Scope and topics:** `pcb-core` · `thermal-reliability`, `dfm-manufacturing`, `testing-inspection`, `benchmarks-tools`
- **Code:** announced_or_mentioned_unverified: The abstract mentions an open resource, but no direct code URL was verified.
- **Dataset or data source:** `reported_in_abstract`: SolDef_AI
- **Application scenario:** DFM and assembly optimization.
- **Problem addressed:** `reported_in_abstract`: The abstract describes the PCB design problem.
- **Final evaluation:** `reported_in_abstract`: The abstract reports an experiment or evaluation; the metric field lists only items explicitly mentioned in the abstract. Metrics: not explicitly listed in the accessible sources.
- **Baselines:** `not_reported_in_accessible_source`: The accessible metadata or abstract does not list a baseline.
- **Evidence boundary:** `abstract`; checked on 2026-08-11.

### A low-cost PCB fabrication process

- **Metadata:** 2014 · 2014 IEEE 64th Electronic Components and Technology Conference (ECTC) · Jack Ou, Alberto Maldonado, Chio Saephan, Farid Farahmand, Michael Caggiano · [paper](https://doi.org/10.1109/ectc.2014.6897601)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`
- **Code:** not_reported_in_accessible_source: The accessible DOI and Crossref metadata do not report a verifiable code repository.
- **Dataset or data source:** `not_reported_in_accessible_source`: The accessible DOI and Crossref metadata do not report a dataset or data source.
- **Application scenario:** The title concerns PCB or board-level design, interconnects, package-to-board SI/PI, or manufacturing and testing. This classification is inferred from the title and the ECTC DOI record; it is not treated as an experimental finding.
- **Problem addressed:** `inferred_from_title`: The paper addresses the PCB or board-level task described by its title. The precise problem boundary requires the full paper.
- **Final evaluation:** `not_reported_in_accessible_source`: The accessible DOI and Crossref metadata do not report final tests, metrics, or numerical results. Metrics: not explicitly listed in the accessible sources.
- **Baselines:** `not_reported_in_accessible_source`: The accessible DOI and Crossref metadata do not list a baseline.
- **Evidence boundary:** `metadata-only`; checked on 2026-08-11.

### Deterministic test for the reproduction and detection of board-level functional failures

- **Metadata:** 2011 · 16th Asia and South Pacific Design Automation Conference (ASP-DAC 2011) · Hongxia Fang, Zhiyuan Wang, Xinli Gu, Krishnendu Chakrabarty · [paper](https://doi.org/10.1109/aspdac.2011.5722239)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`, `testing-inspection`
- **Code:** not_found: No public code repository URL was reported in the verified abstract.
- **Dataset or data source:** `industrial_cases`: Evaluated on an industrial board design.
- **Application scenario:** Deterministic functional scan testing and DFT for reproducing board-level functional failures and No Trouble Found (NTF) screening.
- **Problem addressed:** `reported_in_abstract`: Reproduces board-level functional failures that escape supplier ATE tests by combining functional constraints with scan-based DFT to screen stuck-at, bridging, and crosstalk faults.
- **Final evaluation:** `reported_in_abstract`: Experiments on an industrial design show constrained functional scan test mimics functional state space and reproduces most stuck-at, dominant bridging, and crosstalk failures. Metrics: coverage.
- **Baselines:** `not_reported_in_accessible_source`: The abstract does not report named baseline test flows.
- **Evidence boundary:** `abstract`; checked on 2026-11-26.

### Effects of PCB design variations on bend and ATC performance of lead-free solder joints

- **Metadata:** 2010 · 2010 Proceedings 60th Electronic Components and Technology Conference (ECTC) · Hongtao Ma, Kuo-Chuan Liu, Tae-Kyu Lee, Dong Hyun Kim · [paper](https://doi.org/10.1109/ectc.2010.5490797)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`
- **Code:** not_reported_in_accessible_source: The accessible DOI and Crossref metadata do not report a verifiable code repository.
- **Dataset or data source:** `not_reported_in_accessible_source`: The accessible DOI and Crossref metadata do not report a dataset or data source.
- **Application scenario:** The title concerns PCB or board-level design, interconnects, package-to-board SI/PI, or manufacturing and testing. This classification is inferred from the title and the ECTC DOI record; it is not treated as an experimental finding.
- **Problem addressed:** `inferred_from_title`: The paper addresses the PCB or board-level task described by its title. The precise problem boundary requires the full paper.
- **Final evaluation:** `not_reported_in_accessible_source`: The accessible DOI and Crossref metadata do not report final tests, metrics, or numerical results. Metrics: not explicitly listed in the accessible sources.
- **Baselines:** `not_reported_in_accessible_source`: The accessible DOI and Crossref metadata do not list a baseline.
- **Evidence boundary:** `metadata-only`; checked on 2026-08-11.

### MIOS: a flexible system for PCB manufacturing

- **Metadata:** 1989 · Proceedings of the 1989 26th ACM/IEEE conference on Design automation conference  - DAC '89 · A. C. Hung, P. M. Reddy, P. J. Hammer · [paper](https://doi.org/10.1145/74382.74459)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`
- **Code:** not_found: No public code repository URL was reported in the verified abstract.
- **Dataset or data source:** `not_reported_in_accessible_source`: Industrial manufacturing system paper; no benchmark dataset is reported in the abstract.
- **Application scenario:** CAD- and machine-independent PCB assembly insertion/onsertion system (MIOS) linking multiple PCB CAD tools to multiple placement machines.
- **Problem addressed:** `reported_in_abstract`: Decouples manufacturing assembly data from specific PCB CAD systems and placement machines to support automatic program generation and multi-site resource sharing.
- **Final evaluation:** `reported_in_abstract`: Reports deployment suitability for flexible multi-CAD, multi-machine, multi-site PCB assembly with faster turnaround and reduced software complexity. Metrics: not explicitly listed in the accessible sources.
- **Baselines:** `not_reported_in_accessible_source`: The abstract does not report named baseline assembly systems.
- **Evidence boundary:** `abstract`; checked on 2026-11-26.

### Integrated Computer Aided Design, Documentation and Manufacturing System for PCB Electronics

- **Metadata:** 1983 · Design Automation Conference, Proceedings · M. Tervonen, Hannu Lehikoinen, T. Mukari · [paper](https://doi.org/10.1109/dac.1983.1585689)
- **Scope and topics:** `pcb-core` · `dfm-manufacturing`
- **Code:** not_found: No public code repository was found in the sources checked.
- **Dataset or data source:** `not_reported_in_accessible_source`: The accessible DOI and Crossref metadata do not report a dataset or data source.
- **Application scenario:** DFM and assembly optimization.
- **Problem addressed:** `not_reported_in_accessible_source`: The accessible DOI and Crossref metadata do not report the specific problem statement.
- **Final evaluation:** `not_reported_in_accessible_source`: The accessible DOI and Crossref metadata do not report final tests, metrics, or numerical results. Metrics: not explicitly listed in the accessible sources.
- **Baselines:** `not_reported_in_accessible_source`: The accessible DOI and Crossref metadata do not list a baseline.
- **Evidence boundary:** `metadata-only`; checked on 2026-08-11.
