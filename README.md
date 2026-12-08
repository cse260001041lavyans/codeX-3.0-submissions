# codeX-3.0 Submissions (AI/ML)

**Name:** Lavyans Meher
**Roll No:** 260001041
**Domain:** AI/ML (CSESA codeX 3.0, IIT Indore)

## Files

| File | What it is |
|---|---|
| `cifar100_hyperparameter_tuning.ipynb` | PS0 Part B: CIFAR-100 hyperparameter tuning (3 runs) |
| `experiment_log.csv` | Results of the 3 runs |
| `PS1_TaskB_mnist_kmeans.ipynb` | PS1 Task B: K-Means clustering of MNIST digits |

## PS0 Part B: Hyperparameter tuning

Baseline val_acc = 54.35%. Augmentation lowered it to 49.16%, and adding a higher learning rate lowered it further to 45.82%. The baseline stayed the best.

Note: Colab disconnected, so `experiment_log.csv` was rebuilt from the printed results of Runs 1-3. A fourth experiment (learning-rate schedule) and the final test-set run were not completed.

## PS1 Task B: MNIST clustering

10,000 MNIST images, 10 clusters with K-Means. ARI = 0.347, NMI = 0.477. The elbow curve had no sharp bend and the silhouette scores were low (0.06 to 0.09), so I used k = 10 because there are 10 digits. PCA and t-SNE plots are inside the notebook.

![Elbow and silhouette](elbow_silhouette.png)
![PCA clusters](pca_clusters.png)
![t-SNE clusters](tsne_clusters.png)

## Next steps

- PS0 Part A (optional)         : will attempt later
- PS1 Task A (cats vs dogs CNN) : needs a GPU, which was unavailable on free Colab tonight, so planned for later
