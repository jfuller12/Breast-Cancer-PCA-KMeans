# Exploring Patterns in Breast Tumor Samples Using PCA and K-Means Clustering

Unsupervised learning on the Breast Cancer Wisconsin (Diagnostic) dataset: PCA and K-means clustering of breast tumor samples, with the clusters compared to benign/malignant diagnoses afterward. Individual course project.

Important: This is an educational, exploratory analysis. It is not a medical diagnostic tool and must not be used for clinical decisions.

## Project overview
This project explores whether breast tumor samples can be grouped using measured cell-nucleus characteristics, without giving the known diagnosis labels to the clustering algorithm.

Research question: Do the nuclear measurements alone contain structure that groups the samples, when the known diagnosis is not given to the clustering algorithm?

The analysis applies principal component analysis (PCA) and K-means clustering. After clustering, the groups are compared with the known benign and malignant diagnoses using the Adjusted Rand Index (ARI) and a cluster-by-diagnosis table.

## Dataset
The project uses the Breast Cancer Wisconsin (Diagnostic) dataset from the UCI Machine Learning Repository.

Samples: 569
Numerical features: 30
Diagnoses: 357 benign and 212 malignant
Data type: numerical tabular measurements derived from digitized fine-needle aspirate (FNA) images
Features: measurements describing cell-nucleus radius, texture, perimeter, area, smoothness, compactness, concavity, concave points, symmetry, and fractal dimension

These are image-derived nuclear measurements, not FASTQ reads, gene-expression counts, or sequencing data. The notebook loads the dataset with sklearn.datasets.load_breast_cancer().

## Analysis workflow
1. Load the dataset and inspect its dimensions, data types, descriptive statistics, and missing values.
2. Separate the 30 numerical features from the diagnosis labels.
3. Standardize the numerical features with StandardScaler.
4. Fit PCA to the standardized feature matrix and calculate explained variance.
5. Use the first 10 principal components (PCs) as the primary clustering feature space. The first two PCs are used for 2D visualization only.
6. Fit K-means for K = 2, 3, 4, and 5.
7. Select K using the silhouette score, and report inertia as an additional measure. Diagnosis agreement is not used to select K.
8. Run a sensitivity analysis using 2, 5, 10, and 30 PCs (30 PCs is equivalent to the full standardized feature space).
9. Compare cluster assignments across PC counts using ARI.
10. After selecting the model and K, compare the primary clusters with the diagnosis labels using ARI and a cross-tabulation.

### Keeping diagnosis labels separate
Diagnosis labels are held aside during standardization, PCA, K-means fitting, and selection of K. They are used only for post-clustering evaluation. Cluster identifiers are arbitrary and do not inherently mean benign or malignant.

## Results
Results below come from the executed notebook (random_state=42).

The first 2, 5, and 10 PCs explain 63.24%, 84.73%, and 95.16% of the variance, respectively.
In the primary 10-PC space, K = 2 had the highest silhouette score among the tested values (0.3580).
The sensitivity analysis selected K = 2 for every tested PC count. The 5-, 10-, and 30-PC clusterings were identical (ARI = 1.0000), and the 2-PC clustering was very similar to them (ARI = 0.9858).
The primary model's post-hoc ARI against diagnosis was 0.6707.
Cluster	Benign	Malignant
0	343	37
1	14	175

Figures exported by the notebook are saved in figures/.

## Repository contents
File	Description
Breast_Cancer_PCA_KMeans.ipynb	Jupyter notebook containing the full analysis
figures/	Figures exported by the notebook
README.md	This project overview and run guide
ai_usage.md	Documentation of AI assistance and verification
requirements.txt	Package versions used for the recorded run

## Software and requirements
The environment recorded for the final run was:

- Python 3.13.5
- NumPy 2.3.5
- pandas 2.2.3
- Matplotlib 3.10.8
- scikit-learn 1.8.0

The pinned NumPy and scikit-learn versions require a recent Python (3.11 or newer).

To reproduce the recorded package versions:

bash
python -m pip install -r requirements.txt

To install the libraries without pinning versions:

bash
python -m pip install numpy pandas matplotlib scikit-learn jupyter

## How to run
### Google Colab
Open Google Colab.
Choose File → Upload notebook and upload the .ipynb file, or open it directly from this GitHub repository.
Run the notebook cells from top to bottom.
Review the generated tables, plots, and printed metrics.
Save the executed notebook if you want to preserve the outputs.

### Jupyter
Clone or download this repository.
Install the required packages (see above).
Start Jupyter Notebook or JupyterLab from the repository directory.
Open the project notebook and run all cells in order.

The notebook uses random_state=42 and n_init=20 for K-means reproducibility.

## Limitations
- K-means favors clusters with roughly spherical geometry and may not represent every data structure.
- PCA is a linear dimensionality-reduction method and can omit variation when fewer components are retained.
- Silhouette scores are calculated within each feature space and should not be treated as directly comparable across different numbers of PCs.
- Silhouette scores cannot evaluate K = 1, so the analysis cannot test whether any real cluster structure exists at all.
- The dataset contains image-derived nuclear measurements, not genomic sequencing or gene-expression data.
- Agreement between clusters and diagnoses does not establish causation, clinical validity, or diagnostic performance.

## Author
Jibril Fuller

## References
Hubert, L., & Arabie, P. (1985). Comparing partitions. Journal of Classification, 2(1), 193–218. https://doi.org/10.1007/BF01908075
Jolliffe, I. T., & Cadima, J. (2016). Principal component analysis: A review and recent developments. Philosophical Transactions of the Royal Society A, 374(2065), 20150202. https://doi.org/10.1098/rsta.2015.0202
MacQueen, J. (1967). Some methods for classification and analysis of multivariate observations. In L. M. Le Cam & J. Neyman (Eds.), Proceedings of the Fifth Berkeley Symposium on Mathematical Statistics and Probability (Vol. 1, pp. 281–297). University of California Press.
Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., & Duchesnay, É. (2011). Scikit-learn: Machine learning in Python. Journal of Machine Learning Research, 12, 2825–2830.
Rousseeuw, P. J. (1987). Silhouettes: A graphical aid to the interpretation and validation of cluster analysis. Journal of Computational and Applied Mathematics, 20, 53–65. https://doi.org/10.1016/0377-0427(87)90125-7
scikit-learn developers. (n.d.). Documentation: load_breast_cancer, PCA, and KMeans.
Street, W. N., Wolberg, W. H., & Mangasarian, O. L. (1993). Nuclear feature extraction for breast tumor diagnosis. Proceedings of SPIE, 1905, 861–870. https://doi.org/10.1117/12.148698
Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). Breast Cancer Wisconsin (Diagnostic) [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B
Wolberg, W. H., Street, W. N., & Mangasarian, O. L. (1994). Machine learning techniques to diagnose breast cancer from image-processed nuclear features of fine needle aspirates. Cancer Letters, 77(2), 163–171. https://doi.org/10.1016/0304-3835(94)90099-X
