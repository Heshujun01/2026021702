# 2026021702
# Nanopore Event Analysis Pipeline

This repository provides a complete workflow for analyzing single-channel nanopore or ion channel blocking events, including data preprocessing, event detection, and statistical analysis. The code is designed to be reproducible and user-friendly, with clear instructions for installation, demonstration, and usage.

## 1. System Requirements

### 📦 Software Dependencies
All software dependencies are listed in `requirements.txt` and can be installed via:
```bash
pip install -r requirements.txt
| Package | Version |
|--------|---------|
| numpy | 2.4.2 |
| scipy | 1.17.0 |
| matplotlib | 3.10.8 |
| seaborn | 0.13.2 |
| pandas | 3.0.0 |
| h5py | 3.15.1 |
| hdf5plugin | 6.0.0 |
| pyabf | 2.3.8 |
##These versions have been tested and verified to work together on Python 3.12.
##Operating Systems
Windows 10/11 (64-bit)
macOS 12+
Linux (Ubuntu 22.04+, Debian 12+)
✅ Tested on: Windows 11 + Python 3.12, Ubuntu 22.04 + Python 3.12
Hardware Requirements
Standard desktop computer (Intel i5+/AMD Ryzen 5+ recommended)
8 GB RAM (16 GB recommended for large datasets)
No special hardware required
##2.Installation Guide
#Clone the repository:
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
2.Install Python dependencies:
pip install -r requirements.txt
3.Launch Jupyter Notebook:
jupyter notebook
Typical Install Time: ~2 minutes on a "normal" desktop computer (Intel i5, 16GB RAM).
3. Demo
Instructions to Run on Data
Place your .abf, .h5, or .dbf data files in the same directory as the notebooks.
In Jupyter:
First run D10(file_path).ipynb → generates .npz files and pore-blocking ratios
Then run Figure+3+-+G6P4D11K(0903).ipynb → generates additional .npz files
Finally run demo_20260217.ipynb → reproduces final figures and results
🎯 Expected Output
.npz files containing processed event data
Plots of baseline-corrected traces, event distributions, and pore-blocking ratios
Summary statistics table (e.g., mean dwell time, event amplitude)
⏱️ Expected Run Time
On a "normal" desktop computer (i5, 16GB RAM):
D10...: ~1–2 minutes
G6P4...: ~1–2 minutes
demo_20260217.ipynb: ~30 seconds
4. Instructions for Use
🛠️ How to Run the Software on Your Data
Replace the file paths in D10(file_path).ipynb and Figure+3+-+G6P4D11K(0903).ipynb with your own data.
Run each notebook sequentially.
The generated .npz files will be used as input for demo_20260217.ipynb.
✅ All analysis steps are fully automated and require no manual intervention after setting file paths.
🔁 (OPTIONAL) Reproduction Instructions
To reproduce all quantitative results from the manuscript:
Ensure you use the exact same version of pySNA.py and dbfload.py as provided.
Use the same data preprocessing parameters (e.g., filtering frequency, threshold).
Run the full pipeline in order: D10 → G6P4 → demo.
Compare output plots and tables with those in the paper.
We encourage users to use this pipeline to reproduce all figures and numerical results reported in the manuscript.


