# Cu-Ta
# Zhenze's MSc Project Repository

This repository contains all the computational data and scripts associated with **Zhenze's MSc dissertation project**.  
The work integrates Density Functional Theory (DFT) calculations, database construction, and machine learning validation.

---

## 📂 Project Structure

1. **System Validation**
   - Contains benchmark calculations to validate computational parameters, cut-off energies, and k-point convergence.  
   - These results were used to ensure the reliability of subsequent large-scale simulations.

2. **Database Construction**
   - Includes all scripts and workflow files used for automated dataset generation.  
   - Batch-processing and background DFT calculation scripts are provided, enabling grouped submissions on HPC systems.  
   - Note: File paths in this section are based on the author’s internal work database.  
     Please modify paths according to your own file structure.

3. **Machine Learning Validation**
   - Contains feature extraction, model training, and performance validation scripts.  
   - These scripts were used to test the predictive power of trained models against DFT-calculated targets.

4. **Post-validation Studies**
   - Includes extended verification and additional structure tests performed after model validation.  
   - These were used to confirm the generalisation ability of the ML model and the consistency of DFT results.

5. **Pseudopotential Files**
   - A collection of pseudopotentials used in this project for various atomic species.  
   - All pseudopotentials are compatible with VASP and Quantum ESPRESSO.  
   - Please verify the cut-off energy settings for each potential before running new calculations.

---

## ⚙️ Computational Notes

- During complex structure generation, **high plane-wave cut-off energies** were applied to improve structural robustness.  
  To conserve computational resources, **some output files for simple systems were not saved**.  
  However, all structure and run files are retained for possible retraining or high-precision follow-up calculations.

- If you wish to extend or reuse this database, you can continue the training directly from the existing output results.

---

## 📧 Contact

If you have any questions regarding the workflow, dataset, or file configurations, please contact the author:

**Zhenze Zhao**  
University College London (UCL)  
📩 Email: [ucaqzh0@ucl.ac.uk](mailto:ucaqzh0@ucl.ac.uk)

---

### 💡 Acknowledgement

The author hopes that this repository and accompanying dataset can contribute to your own research and development efforts.

---

*Note: This repository was created as part of the author’s MSc dissertation project.  
All data and code are provided for academic research purposes only.*
