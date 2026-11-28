Low-Weight Deep Learning for Brain Tumor Classification

A lightweight MobileNet-based CNN that classifies brain MRI scans into glioma, meningioma, and pituitary tumor, built to run on low-resource hardware.

Published and presented at the 8th International Conference on Applied Researches in Science and Engineering, Eurogress Conference Center, Aachen, Germany — September 2024.

Authors: Sara Mozafarinezhad, Amene Vatanparast, Akram Salahi (Department of Computer Engineering, Khayyam University, Mashhad, Iran)

Why this project

Most brain tumor classifiers reach high accuracy by using heavy architectures that need a GPU. That makes them impractical for clinics with limited hardware.

The goal here was the opposite trade-off: keep accuracy high while keeping the model small enough to run anywhere. MobileNet averages around 3 million parameters, roughly an order of magnitude below the heavier CNNs commonly used for this task.

Approach

Base model: MobileNet, pretrained, used via transfer learning. Its depthwise separable convolutions split a standard convolution into a per-channel depthwise step and a pointwise step, which is what keeps the parameter count low.

Key modification: the ReLU activation was replaced with ELU, to improve the model's expressiveness without changing the core CNN architecture.

Classification head:

MobileNet (frozen base)
      ↓
Global Average Pooling
      ↓
Dropout
      ↓
Fully Connected
      ↓
Dropout
      ↓
Fully Connected (3 units) + Softmax

Global Average Pooling replaces the usual flatten-plus-dense block: it collapses each feature map to a single value, which cuts parameters further. The two dropout layers handle overfitting.

Dataset

Contrast-Enhanced MRI (CE-MRI), publicly available on figshare: https://figshare.com/articles/dataset/brain_tumor_dataset/1512427

Collected 2005–2010 from 233 patients at Nanfang Hospital (Guangzhou) and General Hospital Tianjin Medical University.

Class	Images
Glioma	1,426
Meningioma	708
Pituitary tumor	930
Total	3,064

Images are 2D slices at 512 × 512, captured in axial, coronal, and sagittal views.

Split: 70% training / 30% testing
Training: 30 epochs, Google Colab

Results
Model	Accuracy	Precision	Recall	F1-Score
Proposed (MobileNet + ELU)	97.67%	97.6%	97%	97.66%
AlexNet	96.8%	97.6%	96.66%	96.66%
SqueezeNet	96.91%	97.66%	97%	96.36%

![Training accuracy over 30 epochs](results/accuracy_curve.png)

![Confusion matrix](results/confusion_matrix.png)

The proposed model outperforms both baselines on accuracy and F1 while using substantially fewer parameters.

Repository structure
.
├── notebooks/
│   └── brain_tumor_classification.ipynb   # training + evaluation
├── src/
│   ├── data.py                            # loading & preprocessing
│   ├── model.py                           # MobileNet + ELU head
│   └── evaluate.py                        # metrics & confusion matrix
├── results/
│   ├── accuracy_curve.png
│   └── confusion_matrix.png
├── requirements.txt
└── README.md
Running it
bash
git clone https://github.com/<your-username>/brain-tumor-classification.git
cd brain-tumor-classification
pip install -r requirements.txt

Download the dataset from the figshare link above and place it under data/. Then open the notebook:

bash
jupyter notebook notebooks/brain_tumor_classification.ipynb
Limitations and future work
The dataset contains only tumor images — no healthy controls — so the model classifies tumor type rather than detecting presence of a tumor.
Single dataset, single institution pair: generalization to other scanners and protocols is untested.
Future work: evaluate on a set combining a smaller pool of malignant MRIs with a larger pool of normal brain MRIs.
Tech stack

Python · TensorFlow/Keras · MobileNet · NumPy · pandas · Matplotlib · Google Colab

Citation
S. Mozafarinezhad, A. Vatanparast, and A. Salahi,
"A Low-weight Deep Learning-Based Approach for Brain Tumor Classification,"
8th International Conference on Applied Researches in Science and Engineering,
Aachen, Germany, September 2024.
Contact

Sara Mozafarinezhad — saramozafarinezhad@gmail.com M.Sc. Informatik, Hochschule Darmstadt
