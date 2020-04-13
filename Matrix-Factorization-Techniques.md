# (a) Non-Negative Matrix Factorization (NMF)
NMF is a dimensionality reduction algorithm by way of matrix factorization. In image segmentation, NMF works like a clustering algorithm. It can be interpreted as a feature extractor. NMF performs unsupervised identification of features of interest. This project uses the NMF algorithm from the python thunder-extraction package.
Following are the hyperparameters that are used to fine-tune the model:
* k (components): number of components
* percentile: value for thresholding (higher means more thresholding)
* overlap: value for determining whether to merge (higher means fewer merges)
* chunk_size: subset of the image




# (b) Sparse PCA
Sparse Principal Components Analysis extends the classic method of PCA for the reduction of dimensionality of data by adding sparsity constraint on the input variables. It finds the sparse components that can optimally reconstruct the data. It has hyperparameters similar to the ones in NMF.