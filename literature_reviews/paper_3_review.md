# Literature Review: Paper 3
## Federated Learning with Privacy Preserving for Multi-Institutional Three-Dimensional Brain Tumor Segmentation

---

## Problem Statement
- Insufficient medical imaging data for deep learning models due to legal, privacy, and technical barriers
- Challenges in data sharing between medical institutions
- Risk of model inversion attacks revealing training examples
- Manual diagnosis issues: subjective interpretation and inter-radiologist variability

---

## Objectives / Goal
Implement federated learning with privacy-preserving techniques for multi-institutional brain tumor segmentation without centralized data sharing while maintaining diagnostic accuracy and patient confidentiality.

---

## Methodology/Theory
**Architecture:** 3D U-Net with encoder-decoder structure

**Federated Learning Setup:**
- Horizontal Federated Learning (HFL) with modified FedAvg algorithm
- 4 clients with non-IID data distribution (37, 50, 80, 100 samples)
- 3 epochs per round, 350-420 total epochs
- Simulated network interruptions (epochs 50-150)

**Privacy-Preserving Techniques:**
- Differential privacy through perturbation methods
- Random noise injection to patient data and local models
- Selective weight sharing (q=0.4-0.5 random selection)
- Data shuffling during training
- Random client disconnections to simulate real-world scenarios

**Two Training Pipelines:**
- Partial Federated: 40-50% random weight sharing
- Full Federated: 100% weight sharing

---

## Software Tools
- **Deep Learning Framework:** Keras with TensorFlow backend
- **Hardware:** NVIDIA Tesla A100 40GB GPU (Google Colaboratory)
- **Optimizer:** Adam (learning rate: 1×10⁻⁴)
- **Weight Initialization:** He-normal
- **Loss Function:** Dice loss with smoothing factor (ε=1)

---

## Test / Experiment
**Dataset:** BraTS 2020 (4 MRI modalities: T1, T1Gd, T2, T2-FLAIR)
- Training: 267 cases
- Validation: 66 cases  
- Testing: 36 cases

**Validation Strategy:**
- Five-fold cross-validation
- Two-step validation: patch-based (128³) and whole-image
- Batch size: 1
- Input preprocessing: intensity normalization, cropping, zero-padding

**Data Augmentation:**
- Channel rescaling (0.9-1.1, 80% probability)
- Intensity shift (±0.1, 10% probability)
- Gaussian noise (σ=0.1)
- Channel dropping (16% probability)
- Random spatial flips (80% probability)

---

## Simulation/Test Data
**Parameters:**
- Clients: 4 with non-IID distribution
- Epochs per round: 3
- Total epochs: 300 (centralized), 350 (full federated), 420 (partial federated)
- Input patch size: 128×128×128
- Training time per client per epoch: 72s, 100s, 154s, 190s
- Federated round time: ~35 minutes

**Target Regions:**
- ET (Enhancing Tumor)
- TC (Tumor Core)
- WT (Whole Tumor)

---

## Result / Conclusion
**Validation Set Performance:**
- Partial Federated: DSC = 86.1% (WT), 83.3% (TC), 79.8% (ET)
- Full Federated: DSC = 86.1% (WT), 82.6% (TC), 80.3% (ET)
- Centralized: DSC = 87.2% (WT), 86.5% (TC), 81.5% (ET)

**Test Set Performance (Partial Federated):**
- DSC: 89.8% (WT), 87.5% (TC), 86.6% (ET)
- HD95: 22.95mm (WT), 8.68mm (TC), 8.32mm (ET)
- Sensitivity: 96.5% (WT), 88.3% (TC), 84.6% (ET)

**Key Findings:**
- Federated models achieved competitive performance with only 1-2% DSC drop vs centralized
- Partial federated model showed lowest HD95 values
- Superior sensitivity in federated models for WT segmentation
- Privacy preservation maintained without significant accuracy loss
- Convergence: centralized (150 epochs), federated (250-350 epochs)

---

## Obstacles/Challenges
- **Non-IID Data:** Patient data across institutions not representative of entire population
- **Unbalanced Data Sizes:** Varying dataset sizes across medical institutions
- **Limited Communication:** Network instability, asynchronous training, client dropouts
- **Convergence Speed:** Federated models require 2-3× more epochs than centralized
- **Computational Overhead:** Each federated round takes ~35 minutes
- **Model Heterogeneity:** Diverse imaging protocols and patient demographics
- **Privacy-Accuracy Trade-off:** Balancing privacy measures with model performance

---

## Terminology
- **BraTS:** Brain Tumor Segmentation Challenge
- **DSC:** Dice Similarity Coefficient
- **ET:** Enhancing Tumor
- **FedAvg:** Federated Averaging
- **FL:** Federated Learning
- **HFL:** Horizontal Federated Learning
- **HD95:** 95% Hausdorff Distance
- **MRI:** Magnetic Resonance Imaging
- **Non-IID:** Non-Independently and Identically Distributed
- **PPTs:** Privacy-Preserving Techniques
- **TC:** Tumor Core
- **WT:** Whole Tumor
- **VFL:** Vertical Federated Learning
- **TFL:** Transfer Federated Learning
- **SMPC:** Secure Multiparty Computation
- **DL:** Deep Learning
- **ED:** Peritumoral Edema
- **NCR/NET:** Necrotic and Non-enhancing Tumor Core

---

## Final Summary

**Key Contributions:**
- First application of FL with advanced PPTs specifically for 3D brain tumor segmentation
- Implemented selective weight sharing mechanism (40-50% random selection) for enhanced privacy
- Demonstrated feasibility of multi-institutional collaboration without data sharing
- Achieved near-centralized performance with robust privacy guarantees
- Introduced modified FedAvg with simulated network interruptions
- Validated on BraTS 2020 with competitive results vs state-of-the-art methods

**Pros:**
- Privacy preservation: No raw data sharing, differential privacy, selective weight transmission
- Competitive accuracy: Only 1-2% DSC drop vs centralized for ET/TC, superior WT performance (+1.5%)
- Better boundary delineation: Partial federated model achieved lowest HD95 across all tumor regions
- Higher sensitivity: Federated models outperformed centralized in WT detection (96.5% vs 93.4%)
- Robustness: Maintained performance with client dropouts and network instabilities
- Scalability: Successfully distributed across 4 non-IID clients with unbalanced data
- Real-world simulation: Intentional client disconnections mimicked practical scenarios

**Cons:**
- Slower convergence: Requires 2-3× more epochs than centralized training
- Higher computational cost: ~35 minutes per federated round vs faster centralized updates
- Slight performance gap: 1-2% lower DSC in TC segmentation compared to centralized
- Limited scalability testing: Only 4 clients tested (not validated for larger networks)
- Incomplete privacy measures: Encryption and blockchain not implemented (reserved for future work)
- Dataset heterogeneity: Performance may vary with diverse imaging protocols
- Communication overhead: Network bandwidth limitations not fully addressed
- No real clinical deployment: Tested only in simulation environment

**Shortcomings:**
- Lack of blockchain integration for enhanced security
- No homomorphic encryption implementation
- Limited exploration of advanced aggregation algorithms beyond FedAvg
- Single dataset evaluation (BraTS 2020 only)
- No cross-dataset generalization testing
- Reward/incentive mechanisms not addressed
- Real-world multi-institutional deployment not validated


