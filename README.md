Research Question: 

Can radiomic features extracted from multi-sequence MRI predict recorded survival duration (in days) in pediatric high-grade glioma patients and do they provide additional predictive value beyond age and sex?

Dataset Access Instructions: 

The Brian Tumor Segmentation in Pediatric Magnetic Resonance Imaging (BraTS-PEDs) dataste (version; DOI: 10.7937/dx5c-tj866) was obtained from The Cancer Imaging Archive (TCIA).

The dataset can be accessed using the following link: 
https://www.cancerimagingarchive.net/collection/brats-peds/

This dataset is publicly available under the Creative Commons Attribution 4.0 (CC BY 4.0) license. Reuse and reditribution are permitted with appropriate attribution and adeherence to TCIA's data-use policies.

The following data were used for this project: 
- training MRI images and corresponding segmentation masks in NIfTI (.nii.gz) format.
- clinical metadata in tab-seperated value (TSV) format.
- Supplementary imaging information in TSV format.

Of the 257 patients in the training cohort, 115 had the requiring imaging, demographic, and recorded survival data and were included in the final analysis.

Map of the Files: 

README - project overview, dataset access instructions, file descriptions, and execution instructions.

preliminary_results.ipynb - preliminary dataset exploration, descriptive statistics, and visualization figures.

Data_Analysis_Final_Project_BMEN_600.ipynb - Main computational notebook that contains the data preparation, radiomic feature extraction, model development, and performance evaluation.

Training/ - patient specific folders that contain four MRI sequences (T1, T1CE, T2, and T2-FLAIR) and corresponding tumor segmentation masks.

BraTS-PEDs_metadata.tsv - Patient demographic and recorded survival information.

BraTS-PEDs_Imaging_Info (1).tsv - supplementary imaging data.

radiomics_features_115.csv - extracted radiomic features for the 115 patients included in the analysis.

radiomics_survival_combined.csv - combined radiomic, demographic, and recorded survival data used for model development.

Results files (.csv) - model performance metrics, out-of-fold predictions, and statistical comparisons.

Figure files (.png) - visualizations of model performance, prediction errors, and comparative results.

Final_Paper_Fig1.ipynb - Code for generating and formatting the figures presented in the final research paper.

Steps to run the analysis: 

## How to Run the Preliminary Analysis

A. Download and organize the dataset
1. Download the training MRI images, segmentation masks, clinical metadata, and supplementary imaging information from TCIA.
2. Extract the downloaded imaging files.
3. Create a folder named BMEN_600 in Google Drive.
4. Place the training images in the Training subfolder and the metadata files directly within the BMEN_600 folder.
5. Ensure that the folder and file names match the paths specified in the computational notebook.

B. Prepare the Computational Environment
1. Open Data_Analysis_Final_Project_BMEN_600.ipynb in Google Colab.
2. Run the initial code cells to mount Google Drive and authorize access.
3. Run the package installation cell to install PyRadiomics.
4. Verify that the directory is set to /content/drive/MyDrive/BMEN_600 or modify the relevant file paths to match your directory.

C. Run the analysis - execute the notebook cells to complete the following:
1. Load the clinical metadata and identify eligible patients.
2. Perform imaging quality control and verify MRI and segmentation mask compatibility.
3. Extract volumetric, shape, first-order intensity, and texture features using PyRadiomics.
4. Combine the extracted radiomic features with clinical and recorded survival data.
5. Train and evaluate the regression models using nested cross-validation.
6. Conduct model comparisons, patient-level error analysis, and bootstrap confidence interval estimation.
7. Perform repeated nested cross-validation and exploratory AUROC analysis using the corresponding final analysis code.
8. Generate and export the resulting tables, performance metrics, and figures.

D. Access the results
The generate CSV files and figures are saved to the designated google drive project folder. These files contain the numerical results as well as the visualizations used to evaluate and compare the model performance.

**Software required:**
The analysis was conducted using Google COlab and Python with the following libraries used:
- pandas
- NumPy
- NiBabel
- PyRadiomics (v3.1.0a2)
- SimpleITK (v2.5.7)
- scikit-learn
- Marplotlib
- tqdm

A google account and google drive storage are required to access the imaging data and save the generated reuslts.

Expected Outputs:

The Data_Analysis_Final_Project_BMEN_600.ipynb notebook generates the numerical results, performance metrics, and statistical analyses required to reproduce tables presented in the final research paper.

The Final_Paper_Fig1.ipynb notebook contains the code used to generate and format the figures the presented in the final research paper.
