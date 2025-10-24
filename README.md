# Blockchain-Enabled Federated Learning for Privacy-Preserving Brain Tumor Classification

[![LaTeX](https://img.shields.io/badge/LaTeX-Document-green.svg)](https://www.latex-project.org/)
[![License](https://img.shields.io/badge/License-Academic-blue.svg)]()

## 📋 Overview

This repository contains the research paper on **"Blockchain-Enabled Federated Learning with Intelligent Reward Mechanisms for Privacy-Preserving Brain Tumor Classification"** — a comprehensive study integrating federated learning, blockchain technology, and intelligent incentivization for secure, privacy-preserving medical diagnostics.

## 🎯 Research Focus

This work addresses critical challenges in healthcare AI:

- **Privacy-Preserving Medical AI**: Protecting patient data while enabling collaborative learning
- **Federated Learning**: Decentralized model training across healthcare institutions
- **Blockchain Integration**: Ensuring transparency, trust, and secure data exchange
- **Intelligent Reward Mechanisms**: Incentivizing quality contributions in federated networks
- **Brain Tumor Classification**: Applying the framework to medical image analysis

## 📂 Project Structure

```
Thesis FL/
├── main.tex                    # Main LaTeX document
├── ref.bib                     # Bibliography references
├── Abstruct.tex               # Abstract section
├── Acknowledgement.tex        # Acknowledgements
├── Acronyms.tex              # List of abbreviations and acronyms
├── Approval.tex              # Approval page
├── Declaration.tex           # Declaration statement
├── Dedication.tex            # Dedication page
├── cover_page.tex            # Cover page
├── chapter1.tex              # Chapter 1: Introduction
├── chapter2.tex              # Chapter 2: Related Work
├── chapter3.tex              # Chapter 3: Methodology
├── chapter4.tex              # Chapter 4: Results
├── chapter5.tex              # Chapter 5: Discussion
├── chapter6.tex              # Chapter 6: Conclusion
├── figure.tex                # List of figures
├── image/                    # Images and figures directory
└── main.pdf                  # Compiled PDF output
```

## 🔧 Prerequisites

To compile this LaTeX document, you need:

- **LaTeX Distribution**: 
  - [TeX Live](https://www.tug.org/texlive/) (Linux/Windows)
  - [MacTeX](https://www.tug.org/mactex/) (macOS)
  - [MiKTeX](https://miktex.org/) (Windows)

- **Required LaTeX Packages**:
  - `inputenc`, `setspace`, `adjustbox`
  - `amsmath`, `amssymb`, `graphicx`
  - `biblatex`, `apacite`, `acronym`
  - `hyperref`, `geometry`, `sectsty`

## 🚀 Compilation

### Using Command Line

```bash
# Compile with pdflatex
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

### Using latexmk (Recommended)

```bash
# Compile and generate PDF
latexmk -pdf main.tex

# Clean auxiliary files
latexmk -c
```

### Using VS Code

If you're using Visual Studio Code with LaTeX Workshop extension:
1. Open `main.tex`
2. Press `Ctrl+Alt+B` (or `Cmd+Option+B` on macOS)
3. The PDF will be generated automatically

## 📝 Document Configuration

The document uses:
- **Paper Size**: A4
- **Margins**: Left: 3cm, Right: 3cm, Top: 3cm, Bottom: 2.5cm
- **Line Spacing**: Double spacing
- **Font Sizes**: 
  - Section: 16pt
  - Subsection: 14pt
  - Body: 12pt
- **Citation Style**: APA with biblatex

## 🔬 Research Components

### Key Technologies Covered

1. **Federated Learning**
   - Decentralized model training
   - Privacy-preserving aggregation
   - Non-IID data handling

2. **Blockchain Technology**
   - Secure transaction logging
   - Smart contracts for automation
   - Distributed trust mechanisms

3. **Intelligent Reward Systems**
   - Contribution quality assessment
   - Fair incentivization schemes
   - Performance-based rewards

4. **Medical Image Analysis**
   - Brain tumor classification
   - MRI image processing
   - Clinical validation

## 📚 References

All references are managed in `ref.bib` using BibLaTeX format. The document uses IEEE citation style for academic rigor.


## 📧 Contact

For questions or academic collaboration, please refer to the author information in the paper.

**Note**: This research explores the intersection of blockchain technology, federated learning, and medical AI to create privacy-preserving, trustworthy, and incentivized collaborative diagnostic systems for healthcare applications.

