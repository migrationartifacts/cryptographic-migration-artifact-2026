# cryptographic-migration-artifact-2026
Experimental code and reproducibility materials for cryptographic migration research

# Cryptographic Migration: Experimental Artifact

## Overview

This repository contains the experimental code and reproducibility documentation accompanying a research study on dependency-aware cryptographic migration.

The artifact provides implementations and evaluation procedures for the proposed migration model, synthetic graph experiments, and analysis of a microservice call graph.

## Repository Structure

- `code/` — Experimental notebook and implementation.
- `data/` — Dataset acquisition and preparation instructions.
- `results/` — Documentation of experimental outputs.
- `docs/` — Reproducibility, dataset, and manuscript-to-code documentation.
- `requirements.txt` — Python dependencies.

## Requirements

The experiments use Python and commonly available scientific computing libraries.

Install dependencies using:

```bash
pip install -r requirements.txt
```

## Experimental Code

The primary experimental notebook is:

`code/complete_experimental_code.ipynb`

The notebook contains the implementations and evaluation procedures used in the experiments.

## Dataset

The microservice call graph used in the evaluation is available from the Alibaba OpenTelemetry dataset.

Dataset acquisition and preprocessing instructions are provided in:

`docs/DATA.md`

The raw dataset is not redistributed in this repository.

## Reproducibility

Instructions for reproducing the experiments, including validation, synthetic graph evaluation, migration analysis, and baseline comparisons, are provided in:

`docs/REPRODUCIBILITY.md`

## Experimental Results

Descriptions of the result files and their corresponding experiments are provided in:

`results/README.md`

Only generated and verified experimental outputs should be included.

## Manuscript Mapping

The correspondence between the manuscript's experimental sections and the implementation is documented in:

`docs/MANUSCRIPT_CODE_MAPPING.md`

## Anonymous Review

This repository is intended to provide the experimental materials required to inspect and reproduce the reported results.
