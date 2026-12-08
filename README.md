### Hi, I'm Triantafyllia 👋

I trained as a biologist at the University of Crete, with a lab thesis on a point-of-care test for arboviruses. Afterwards, at IMBB-FORTH, I designed primers across more than 50,000 viral genomes, and that is what pulled me towards code.

Now I'm finishing an MSc in Applied Computational Life Sciences at ZHAW (Switzerland). My thesis is on genotyping short tandem repeats from single-cell sequencing data, working with Python, R, Rust and an HPC cluster.


#### Projects

| Project | What it shows |
|---|---|
| [**Cancer type from gene expression**](https://github.com/triantafylliagiora/tcga-cancer-type-prediction) | PyTorch feed-forward network vs Transformer on 2,797 TCGA RNA-seq samples (5 cancer types). The simple network wins, 92.0% vs 84.6% test accuracy; most errors are colon vs rectum. |
| [**Breast cancer classification**](https://github.com/triantafylliagiora/breast-cancer-classification) | Logistic regression, random forest, gradient boosting and a voting ensemble in scikit-learn; 99.1% test accuracy, 97.6% ± 0.8% in cross-validation, with a focus on missed cancers. |
| [**Sequence clustering with WPGMA**](https://github.com/triantafylliagiora/genomic-sequence-clustering-wpgma) | Needleman-Wunsch alignment, Jukes-Cantor distances and WPGMA trees written from scratch, tested against SciPy. |
| [**Bioreactor forecasting (hackathon, 2nd place)**](https://github.com/triantafylliagiora/SDSC-STEM4Health-group15) | SDSC STEM4Health hackathon: hybrid mechanistic + ML model forecasting 13 days of CHO cell culture (6.81% MAPE on hidden batches). I built the shared data split, the ML model with soft sensors and the anomaly screen. |
| [**Fair water allocation in rural Nepal**](https://github.com/triantafylliagiora/water-allocation-optimisation) | Convex optimisation with equity weights, solved with Lagrange-Newton and simulated annealing; both reach the same optimum, and the multiplier gives the shadow price of water. |
| [**Brain MRI ventricle segmentation**](https://github.com/triantafylliagiora/mri-ventricle-segmentation) | Training-free pipeline (N4 bias correction, multi-Otsu, morphology, 3D seed) segmenting the lateral ventricles in T2 MRI from 3 scanners; Dice 0.79 ± 0.06 against hand-traced slices. |
| [**Can we trust a predicted protein function?**](https://github.com/triantafylliagiora/protein-function-calibration) (group project, 3 people) | GO term prediction for 13,351 human proteins from ProtT5 and ESM-2 embeddings, tested on random, sequence-identity and time splits. On new biology the ensemble's Fmax (Molecular Function) drops from 0.62 to 0.35 and the models turn overconfident. My part: the models and baselines (logistic regression, MLP, deep ensemble of 5, DIAMOND), ESM-2 embeddings on the ZHAW GPU cluster, the data figures and the related-work review. |

#### Tools I use

Python (pandas, scikit-learn, PyTorch) · R / Bioconductor · Bash, SLURM · Rust · SQL · Git
