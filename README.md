# 🧬 Computational Redox Engineering
> ⚡ End-to-end pipeline for modelling haem protein systems, combining AI-based structure prediction with redox analysis.

This repository implements an end-to-end computational pipeline combining deep learning-based protein–ligand structure prediction with downstream redox analysis for haem-containing protein systems. It includes GPU-accelerated Chai-1 inference workflows leveraging PyTorch and CUDA, with scalable execution on high-performance computing (HPC) clusters via SLURM.

The overall aim is to support computational redox engineering by generating structural models that can be used to study electron transfer and redox-relevant properties in haem proteins.

---

## 🚀 Key Features

- 🤖 AI-driven protein–ligand structure prediction (Chai-1)
- 🧬 Support for single-heme and multi-heme systems
- ⚡ GPU-accelerated inference using PyTorch (CUDA) for high-throughput structure prediction
- 🔄 Batch processing of protein–ligand combinations
- 🖥️ Scalable HPC execution on GPU clusters via SLURM job scheduling
- 📊 Integration with downstream redox analysis pipelines
- 📁 Structured workflow for reproducibility and scalability

---

## 🧠 Workflow Overview

1. Prepare FASTA inputs for haem-containing protein systems  
2. Run Chai-1 inference to generate structural candidates  
3. Store outputs and ranking information  
4. Perform downstream redox analysis using BioDC  
5. Aggregate and analyse results across protein systems  

---

## 🧬 My Contribution

- Developed automated Chai-1 workflows for haem-containing protein systems  
- Built pipelines for both single-heme and multi-heme configurations  
- Implemented GPU-aware batch processing and memory handling  
- Added error handling for failed jobs and CUDA out-of-memory issues  
- Optimised workflows for GPU-based execution and large-scale batch processing on HPC clusters
- Adapted workflows to better support haem protein structure prediction and redox-focused analysis  

---

## 🧱 System Architecture

This project is structured as a modular pipeline with two main components:

- **Chai-based structural prediction layer** (`src/`)  
- **BioDC-based redox analysis module** (`protein-redox-pipeline/`)  

This separation enables scalable integration of AI-driven structure prediction with downstream redox modelling workflows.

---

## 📁 Project Structure

```text
Computational-redox-engineering/
├── README.md
├── LICENSE
├── src/
│   ├── run_chai_one_heme.py
│   └── run_chai_two_hemes.py
├── protein-redox-pipeline/      # BioDC-based redox analysis module
│   ├── BioDC/                  # Core BioDC engine
│   ├── Modules/                # Internal BioDC modules
│   ├── ForceFieldLib/          # Force field parameters
│   ├── Examples/               # Example inputs and configurations
│   ├── src/                    # Pipeline scripts (run_pipeline.py, analysis.py)
│   ├── README.md               # Original BioDC documentation
│   └── LICENSE                 # MIT License (BioDC)
├── data/
│   └── final_sequences.fasta
├── hpc/
│   ├── run_chai_one_heme.slurm
│   └── run_chai_two_hemes.slurm
├── outputs/
│   ├── chai_oneheme_predictions/
│   ├── chai_twoheme_predictions/
│   └── logs/
└── .gitignore
```

---

## ⚙️ Core Scripts

### `run_chai_one_heme.py`
Runs Chai-1 inference on protein–ligand pairs using FASTA inputs, generating predicted structures and ranking scores.

### `run_chai_two_hemes.py`
Extends the workflow to multi-heme systems by processing protein + two ligand combinations for structure prediction.

---

## ⚙️ Usage

### Run single-heme inference

```bash
python src/run_chai_one_heme.py
```

### Run two-heme inference

```bash
python src/run_chai_two_hemes.py
```

---

## 🖥️ HPC Execution

```bash
sbatch hpc/run_chai_one_heme.slurm
sbatch hpc/run_chai_two_hemes.slurm
```

---

## 📊 Outputs

The pipeline generates:

- Predicted protein–ligand structural models  
- Ranked model confidence scores  
- Output directories for each protein–ligand system  
- Logs and intermediate files for debugging and analysis  
- Data suitable for downstream redox analysis  

---

## 🔍 Example Insight

Preliminary modelling across haem protein systems demonstrates variation in predicted structural configurations depending on ligand composition, highlighting potential structural determinants influencing redox behaviour and electron transfer efficiency.

---

## 🧠 Applications

- Redox engineering of haem proteins  
- Electron transfer pathway modelling  
- Bioelectronic materials design  
- AI-assisted protein–ligand modelling  
- Computational biophysics and structural biology  

---

## ⚠️ License & Attribution

This repository includes original workflow development, analysis code, and project organisation by Hasini De Silva.

It also builds upon external tools:

- BioDC (MIT License) – for redox-related computational analysis  
- Chai-1 – for protein–ligand structure prediction  

Please refer to included license files for full details.

---

## 👤 Author
**Hasini De Silva**  

---

## 📌 Notes

This repository is actively being refined to improve:

- workflow organisation and reproducibility  
- integration between structural prediction and redox analysis  
- scalability for larger protein datasets  
- downstream analysis and visualisation  

---
