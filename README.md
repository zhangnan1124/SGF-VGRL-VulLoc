# SGF-VGRL-VulLoc
Code and scripts for the paper "A Line-Level Vulnerability Localization Method Integrating Program Structure and Learning to Rank".
# SGF-VGRL-VulLoc

Code and scripts for the paper:

**A Line-Level Vulnerability Localization Method Integrating Program Structure and Learning to Rank**

## Overview

This repository provides the implementation of the proposed line-level vulnerability localization framework, which integrates program structural information and learning to rank. The framework consists of:

- **Structure-Gated Fusion (SGF)**: integrates CFG coverage information and CFG/DFG statistical features into CodeBERT contextual representations.
- **Vulnerability-Guided Ranking Learning (VGRL)**: learns token-level localization scores through margin-based ranking constraints with vulnerable-line supervision and CFG-guided hard negative sample selection.

## Environment

- Python 3.9.23
- PyTorch 2.5.1+cu121
- Transformers 4.44.2
- Pre-trained encoder: `microsoft/codebert-base`
- Joern for CFG/DFG extraction

## Datasets

- **Big-Vul**: obtained from its original source (Fan et al., MSR 2020).
- **ICVul**: obtained from its original source (Lu et al., MSR 2025).

The datasets are publicly available from their original sources and are not redistributed in this repository.

## Repository Structure

```text
.
├── README.md
├── src/                # model and training code
├── scripts/            # preprocessing and experiment scripts
└── configs/            # configuration files
