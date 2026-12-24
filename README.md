# Q-AICRAFT

### Quantitative AI-Driven Cheminformatics Research and Explainable Modelling Framework Toolkit

**Version 1.0.0 | Windows Desktop Edition | Offline Scientific Computing**

---

## Overview

Q-AICRAFT is an integrated desktop research platform designed for cheminformatics, quantitative structure–activity relationship (QSAR) modelling, molecular property prediction, machine learning and explainable artificial intelligence.

The application provides a unified scientific workspace covering the entire molecular modelling workflow, from initial dataset preparation to model development, evaluation, interpretation and external molecular prediction.

This repository contains the Windows application installer and the comprehensive illustrated user manual. Application source code is not included.

---

## Key Features

- Molecular dataset upload, curation and statistical analysis.
- RDKit, Mordred and PaDEL descriptor and fingerprint generation.
- Molecular graph representation and SMILES-based tokenization.
- TRAIN-only feature treatment and leakage-aware preprocessing.
- Multiple dataset division and feature selection methods.
- Hyperparameter optimization and automated model development.
- Cross-validation and robustness analysis.
- Regression performance evaluation.
- Applicability Domain assessment and Domain Support Scores.
- SHAP-based global and local model interpretation.
- Token, atom, bond and fragment-level explanations.
- Single-compound and batch external prediction.
- Integrated molecular structure editor.
- CPU and supported CUDA GPU acceleration.
- Offline scientific processing and persistent workspaces.
- High-resolution scientific plots and comprehensive downloadable reports.

---

## Supported Models

Q-AICRAFT supports **34 predictive models** across five modelling families.

| Model family | Number of models |
|---|---:|
| Classical Machine Learning | 17 |
| Tabular Deep Learning | 5 |
| SMILES Tokenizer Models | 5 |
| Molecular Graph Models | 5 |
| Ensemble Models | 2 |
| **Total** | **34** |

### Classical Machine Learning

- Random Forest
- Extra Trees
- XGBoost
- NuSVR
- AdaBoost
- Histogram Gradient Boosting
- Gradient Boosting
- Decision Tree
- Support Vector Regression
- K-Nearest Neighbors
- CatBoost
- LightGBM
- Multiple Linear Regression
- Ridge Regression
- Partial Least Squares
- Scikit-learn MLP
- Elastic Net

### Tabular Deep Learning

- Multilayer Perceptron (PyTorch)
- Deep Neural Network
- Bayesian Neural Network
- Autoencoder
- Variational Autoencoder

### SMILES Tokenizer Models

- Convolutional Neural Network (CNN)
- Recurrent Neural Network (RNN)
- Long Short-Term Memory (LSTM)
- Gated Recurrent Unit (GRU)
- Transformer

### Molecular Graph Models

- Graph Neural Network (GNN)
- Graph Convolutional Network (GCN)
- Graph Attention Network (GAT)
- Message Passing Neural Network (MPNN)
- Chemprop

### Ensemble Models

- Stacking Ensemble
- Weighted Ensemble

---

## System Requirements

| Component | Requirement |
|---|---|
| Operating system | Windows 10 or Windows 11, 64-bit |
| Processor | Compatible x64 processor |
| Memory | Sufficient RAM for the selected dataset and modelling workload |
| Storage | Sufficient free space for the installer, application, scientific datasets and generated results |
| Graphics processor | Optional CUDA-compatible NVIDIA GPU |
| Java | Java Development Kit 24 |
| Desktop runtime | Microsoft Edge WebView2 Runtime |
| Archive extraction | WinRAR, 7-Zip or another compatible RAR extraction utility |
| Internet | Required for downloading the files and any missing prerequisites; normal scientific processing is local |

Memory, storage and GPU requirements depend on dataset size, descriptor count, molecular representation and model complexity.

A numerical minimum hardware configuration has not been formally established.

---

## Prerequisites

Before installing Q-AICRAFT, verify that the following components are available on your computer. Install them separately if they are missing or the corresponding bundled component cannot be initialized.

### 1. Java Development Kit 24 (JDK 24)

Java is associated with Java-based cheminformatics functionality, including PaDEL descriptor and fingerprint generation.

**Official download:**

[Download Java SE Development Kit 24](https://www.oracle.com/java/technologies/javase/jdk24-archive-downloads.html)

Installation:

1. Open the official Java SE 24 download page.
2. Select the **Windows x64 Installer**.
3. Download and run the installer.
4. Follow the installation instructions.
5. Open Command Prompt and execute:

    `java -version`

6. Confirm that Java 24 is available.

Java 24 is an archived, non-LTS release. Use the specified version for compatibility with the documented configuration and review the vendor's security and support information.

### 2. Microsoft Edge WebView2 Runtime

WebView2 is required to render the Q-AICRAFT desktop interface.

**Official download:**

[Download Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)

Installation:

1. Open the official Microsoft download page.
2. Locate **Evergreen Standalone Installer**.
3. Download the **x64** version.
4. Run the installer and complete the installation.

Many Windows computers already have WebView2 installed. The Q-AICRAFT installer also includes prerequisite handling, but manual installation may be necessary if the runtime is missing or its installation fails.

### 3. Optional NVIDIA GPU Driver

Users intending to use CUDA acceleration should install a compatible NVIDIA graphics driver.

[Download NVIDIA Drivers](https://www.nvidia.com/Download/index.aspx)

A dedicated NVIDIA GPU is not required for CPU-supported workflows.

### Bundled Dependencies

Q-AICRAFT includes its scientific runtime and required application packages.

Separate installation of Python, Node.js, Rust, Git or the individual machine learning and cheminformatics libraries is not part of the normal user installation workflow.

---

## Download Q-AICRAFT

Navigate to the **Releases** section of this repository and open version **v1.0.0**.

Download both installer archive volumes:

| File | Description |
|---|---|
| `Q-AICRAFT_Setup.part1.rar` | Installer archive — Part 1 |
| `Q-AICRAFT_Setup.part2.rar` | Installer archive — Part 2 |

Both archive files are required to reconstruct the complete installer.

The user manual is available separately in the repository.

---

## Extracting the Installer

The installer is distributed in two RAR volumes because of GitHub's individual release asset size limit.

### Step 1 — Download both archive files

Download:

- `Q-AICRAFT_Setup.part1.rar`
- `Q-AICRAFT_Setup.part2.rar`

### Step 2 — Place both files together

Keep both files in the same folder.

Do not rename either archive file independently.

### Step 3 — Extract the installer

1. Right-click `Q-AICRAFT_Setup.part1.rar`.
2. Select **Extract Here** using WinRAR.
3. Wait for extraction to complete.

The extraction utility automatically reads both archive volumes and reconstructs the complete installer.

The extracted file will be:

**Q-AICRAFT_Setup.exe**

There is no need to extract the second archive separately.

The original installer size is approximately **3.08 GiB (3.31 GB)**.

---

## Installer Integrity Verification

To verify that the extracted installer is complete and unmodified, open PowerShell in the directory containing `Q-AICRAFT_Setup.exe`.

Execute:

    Get-FileHash ".\Q-AICRAFT_Setup.exe" -Algorithm SHA256

The expected SHA-256 checksum is:

    c6378971b978b8d14ebeecb2d2fa1cca4db9e904b27d52d10248dc7080889e26

Uppercase and lowercase hexadecimal characters represent the same checksum.

If the calculated hash does not match, do not run the installer. Download the archive files again and repeat the extraction.

---

## Installation Instructions

### Step 1 — Prepare the computer

Ensure that:

- Windows is running on a compatible 64-bit computer.
- Java 24 and WebView2 requirements have been addressed.
- Sufficient free storage space is available.
- Both installer archive parts have been successfully extracted.
- The extracted installer matches the published SHA-256 checksum.

### Step 2 — Launch the installer

Double-click `Q-AICRAFT_Setup.exe`.

The current private installer is unsigned, so Windows may display an unknown-publisher or reputation-based warning. Verify the download source and file integrity before deciding whether to proceed.

### Step 3 — Select the installation directory

Follow the installation wizard.

Choose the preferred installation location and shortcut options, where available.

### Step 4 — Complete installation

Click **Install** and wait for the bundled application components and scientific runtime to be installed.

Installation time depends on the processor and storage performance of your computer.

### Step 5 — Launch Q-AICRAFT

After installation is complete, open Q-AICRAFT using its desktop or Start Menu shortcut.

Allow the application to initialize its local backend service.

The scientific workspace will become available once startup is complete.

---

## Getting Started

A typical Q-AICRAFT modelling workflow follows these stages:

1. Initial Data Upload
2. Data Curation
3. Feature Generation
4. Feature Treatment
5. Dataset Division
6. Dataset Analysis
7. Feature Selection
8. Hyperparameter Optimization
9. Model Development
10. Results and Evaluation
11. CV Robustness
12. Applicability Domain
13. SHAP / Graph Attribution
14. External Prediction

The required stages depend on the selected molecular representation and model family.

For example, SMILES tokenizer models bypass traditional descriptor generation, treatment and selection. Molecular graph workflows use graph-specific representations.

Feature Treatment is configured before Dataset Division and fitted using TRAIN compounds after partition assignment.

Refer to the user manual for detailed instructions.

---

## User Manual

The repository includes the complete illustrated Q-AICRAFT user manual.

[Download the Q-AICRAFT User Manual](Q-AICRAFT_User_Manual_Compressed.pdf)

The manual includes:

| Content | Coverage |
|---|---:|
| Pages | 130 |
| Chapters | 22 |
| Authentic desktop screenshots | 118 |
| Registered models documented | 34 |
| Worked tutorials | 9 |
| Reference tables | 26 |

The manual covers system requirements, dataset preparation, all major scientific workflows, model configurations, evaluation metrics, molecular interpretation, external prediction, troubleshooting and scientific best practices.

It also includes clickable contents, PDF bookmarks, a glossary and an alphabetical subject index.

The manual predates the final Feature Treatment handoff correction. The current application automatically refreshes fitted treatment results after successful Dataset Division.

---

## Troubleshooting

| Problem | Suggested action |
|---|---|
| Archive extraction fails | Confirm that both RAR parts are present in the same directory and are fully downloaded. |
| Installer checksum does not match | Download and extract both archive parts again. |
| Application interface does not load | Verify that Microsoft Edge WebView2 Runtime is installed and functioning. |
| PaDEL feature generation is unavailable | Verify the bundled Java runtime and Java 24 configuration. |
| CUDA device unavailable | Check NVIDIA GPU compatibility and driver installation. Use CPU execution where supported. |
| Scientific operation takes a long time | Allow processing to complete. Large datasets and complex models may require substantial computational resources. |
| Progress updates temporarily stop | Allow the application to reconnect and recover the latest job status. Avoid submitting duplicate jobs. |
| Download or prediction is unavailable | Verify that the preceding scientific workflow completed successfully. |

Consult the user manual for additional troubleshooting procedures.

---

## Developer Credits

| Developer | Role |
|---|---|
| **Rwitabrata Pan** | Owner and Lead Developer |
| **Indrasis Dasgupta** | Co-developer |
| **Sounil Mukhopadhyay** | Co-developer |
| **Sreemoyee Ghosh** | Co-developer |

---

## Technology Stack

- Rust and Tauri
- React and TypeScript
- Python and FastAPI
- Microsoft Edge WebView2
- RDKit, Mordred and PaDEL
- Scikit-learn
- PyTorch
- PyTorch Geometric
- Chemprop
- Optuna
- SHAP
- NVIDIA CUDA

---

## Research Notice

Q-AICRAFT is designed for scientific research, educational applications and quantitative molecular modelling.

Predictive results depend on dataset quality, molecular representation, experimental response values, model configuration and validation methodology.

Predicted molecular properties and model explanations should not be treated as experimental confirmation or clinical evidence.

---

## Distribution Notice

This repository provides the compiled Q-AICRAFT Windows application and user documentation rather than its source code.

The current unsigned installer has been verified for private use. Public redistribution qualification remains pending, including applicable third-party dependency requirements.

---

**Q-AICRAFT — Integrating quantitative cheminformatics, predictive intelligence and explainable modelling into a unified scientific workspace.**