# Mackey Lentz

I am a Third-year **Data Science** major and **History** minor at the **University of Virginia**.
I like projects that turn messy real-world data into something useful, from image classifiers to small web apps that run in the cloud.

📫 **msm4eh@virginia.edu**
<!-- Add your LinkedIn here, e.g.  · 🔗 [LinkedIn](https://www.linkedin.com/in/mackey-lentz) -->

---

## Skills

**Languages:** Python · SQL · HTML
**Data & ML:** pandas · NumPy · scikit-learn · PyTorch · torchvision · matplotlib · UMAP / t-SNE
**Web & Cloud:** Flask · Docker · Azure Blob Storage · Azure App Service · GitHub Actions
**Tools:** Git & GitHub · VS Code · Codespaces · pytest

---

## Featured Projects

### [Trash Classification with Deep Learning](https://github.com/msm4eh/NN-Final-Project)
*PyTorch · ResNet-18 · transfer learning · Grad-CAM · UMAP*

A team project: an image classifier that sorts photos of household waste into Copenhagen's 7 recycling bins. We fine-tuned a pretrained ResNet-18 on objects cropped from the TACO dataset plus food-waste photos from TU Wien.
- Compared three learning-rate setups over several seeds. Fine-tuning with the backbone learning rate cut by 10× did best: **0.645 macro-F1**, against 0.529 with a frozen backbone.
- Final model: **73.6% test accuracy** across 7 imbalanced classes.
- Checked what the model learned with **Grad-CAM** heatmaps and **PCA / t-SNE / UMAP** embedding plots, and studied where its mistakes came from.
- Reproducible pipeline with seeded splits, pytest tests and GitHub issue templates for tracking experiments.

### [Photo Gallery Web App](https://github.com/msm4eh/finalcasestudy)
*Flask · Docker · pytest*

A containerized Flask app for uploading and browsing photos. It checks file types on upload, has a gallery view, comes with tests and runs with a single `docker run`.

### [Cloud Image Upload API](https://github.com/msm4eh/case07)
*Flask · Azure Blob Storage · Azure App Service · GitHub Actions*

A REST API with upload, gallery and health endpoints that stores images in Azure Blob Storage. GitHub Actions deploys it to Azure automatically.

### [College Graduation-Rate Data Prep](https://github.com/msm4eh/data_cleaning_lab)
*pandas · scikit-learn*

Cleaned and prepared a US college dataset to predict whether a school's on-time graduation rate is above the median: filled missing values, encoded categories, scaled features and built train/test splits.
