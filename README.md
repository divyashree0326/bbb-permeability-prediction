# Blood-Brain Barrier Permeability Prediction

*A beginner-level computational study using molecular descriptors and machine learning.*

## 1. Overview

The blood-brain barrier (BBB) is a protective barrier between the bloodstream and the brain. While it protects the brain from many potentially harmful substances, it also creates a major challenge in drug development.

Many drugs intended to treat neurological and psychiatric disorders need to reach the brain to work effectively. However, not all molecules can cross the BBB. Predicting which molecules may enter the brain is therefore an important part of developing central nervous system (CNS) therapeutics.

In this project, I explored whether basic molecular properties could be used to predict BBB permeability using machine learning.

I was also interested in a second question: **Does a model perform equally well when tested on unfamiliar molecular structures rather than randomly selected molecules?**

## 2. Research Questions

1. Can basic physicochemical properties help predict whether a molecule is BBB-positive or BBB-negative?
2. How does model performance change between random and molecular scaffold-based data splitting?
3. Do additional molecular descriptors improve prediction?
4. How does a machine learning model compare with a simple TPSA-based classification rule?

## 3. Dataset

The project uses the classification dataset from the Blood-Brain Barrier Database (B3DB).

**Original publication:**

Meng, F., Xi, Y., Huang, J., & Ayers, P. W. (2021). A curated diverse molecular database of blood-brain barrier permeability with chemical descriptors. *Scientific Data, 8*, 289.

**Dataset:** [B3DB GitHub Repository](https://github.com/theochem/B3DB)

### Data cleaning

The original dataset contained 7,807 molecular records.

The following steps were performed:

- Removed 2 molecules with unreadable SMILES representations.
- Checked for structures with conflicting BBB labels.
- Converted valid molecular structures into canonical SMILES.
- Removed duplicate molecular structures.

No conflicting-label structures were found.

| Dataset summary | Count |
|---|---:|
| Original records | 7,807 |
| Unreadable SMILES | 2 |
| Conflicting structures | 0 |
| Final molecules | 7,805 |
| BBB-positive (BBB+) | 4,956 |
| BBB-negative (BBB−) | 2,849 |
| Unique molecular scaffolds | 2,439 |

### Class distribution

The cleaned dataset contained approximately 63.5% BBB-positive and 36.5% BBB-negative molecules.

![BBB class distribution](figures/01_class_balance.png)

## 4. Methodology

### Molecular descriptors

Eight physicochemical descriptors were calculated using RDKit.

**Core descriptors:**
- Molecular Weight (MolWt)
- Lipophilicity (LogP)
- Topological Polar Surface Area (TPSA)

**Additional descriptors:**
- Hydrogen Bond Donors (HBD)
- Hydrogen Bond Acceptors (HBA)
- Number of Rotatable Bonds
- Number of Aromatic Rings
- Fraction of sp3 Carbon (FracCSP3)

Two feature configurations were investigated:

- Core 3: Molecular Weight, LogP and TPSA.
- All 8: All eight calculated descriptors.

### Machine learning models

Two classification algorithms were evaluated:

- Logistic Regression
- Random Forest

Two simple baselines were also included:

- Majority-class classifier.
- TPSA-based classification rule using a cutoff of 90 Å².

The TPSA rule was used as a heuristic baseline, not as a trained machine learning model.

### Data splitting and validation

Three evaluation approaches were used:

1. Random stratified train-test split (80:20).
2. Molecular scaffold-based train-test split.
3. Five-fold scaffold-grouped cross-validation.

In a random split, structurally similar molecules can appear in both training and testing sets.

A scaffold split groups molecules according to their shared chemical frameworks, making it more challenging for a model to predict molecules with unfamiliar structures.

### Feature ablation

I also explored the contribution of individual descriptors through two experiments:

- Adding individual descriptors to the Core 3 configuration.
- Removing individual descriptors from the All 8 configuration.

### Evaluation metrics

Models were evaluated using:

- Accuracy
- Balanced Accuracy
- Precision
- Recall
- F1-score
- Matthews Correlation Coefficient (MCC)
- ROC-AUC

## 5. Results and Observations

### 5.1 Random split vs scaffold split

The Random Forest model using all eight descriptors achieved a ROC-AUC of **0.947 on the random test set**, but this decreased to **0.774 on the scaffold test set**.

| Model | Features | Random ROC-AUC | Scaffold ROC-AUC |
|---|---|---:|---:|
| Logistic Regression | Core 3 | 0.810 | 0.727 |
| Logistic Regression | All 8 | 0.829 | 0.732 |
| Random Forest | Core 3 | 0.934 | 0.740 |
| Random Forest | All 8 | 0.947 | 0.774 |

The random test set contained 78.3% of molecules whose scaffolds were also present in the training set. The scaffold test set had no scaffold overlap with the training set.

This suggests that random splitting may give an overly optimistic estimate of performance when structurally related molecules are shared between training and testing data.

The scaffold-based evaluation provided a more challenging test of how well the models generalised to unfamiliar molecular structures.

![Random vs scaffold model comparison](figures/03_random_vs_scaffold_fixed.png)

### 5.2 Scaffold-grouped cross-validation

Five-fold scaffold-grouped cross-validation was used to examine model performance across different scaffold-based folds.

| Model | Features | Mean ROC-AUC | Standard deviation |
|---|---|---:|---:|
| Logistic Regression | Core 3 | 0.811 | 0.049 |
| Random Forest | Core 3 | 0.845 | 0.033 |
| Logistic Regression | All 8 | 0.825 | 0.047 |
| Random Forest | All 8 | 0.884 | 0.039 |
| TPSA rule | TPSA only | 0.812 | 0.049 |

The Random Forest model using all eight descriptors achieved the highest mean ROC-AUC of 0.884.

Its mean ROC-AUC was 0.072 higher than the TPSA baseline, and it performed better than the baseline in all five folds.

These cross-validation results are separate from the single scaffold test-set results reported above.

### 5.3 Feature ablation

The Core 3 Random Forest configuration achieved a mean ROC-AUC of 0.845 across five scaffold-grouped folds.

Adding rotatable bonds individually increased the mean ROC-AUC to 0.862, the highest result among the individual descriptor additions.

When descriptors were removed from the All 8 configuration, removing TPSA and rotatable bonds produced the largest decreases in mean ROC-AUC.

This suggests that molecular flexibility and polarity-related properties may contribute useful information. However, these differences should not be interpreted as definitive evidence of individual feature importance.

![Feature ablation results](figures/04_ablation_fixed.png)

### 5.4 ROC curve

The ROC curves compare the Random Forest models using Core 3 and All 8 descriptors against the TPSA-only baseline on the scaffold test set.

The All 8 configuration achieved the highest ROC-AUC among these approaches.

![ROC curves on scaffold test set](figures/05_roc.png)

### 5.5 Bootstrap comparison and error analysis

On the single scaffold test set, the Random Forest model using all eight descriptors achieved a ROC-AUC improvement of 0.029 over the TPSA rule.

The 95% bootstrap interval was 0.011 to 0.049.

Since zero was outside this interval, the estimated improvement was positive on this test set. However, the improvement itself was relatively small.

The bootstrap resampled individual molecules rather than molecular scaffolds, so the interval does not fully account for scaffold-level clustering.

At a threshold of 0.5, the model labelled 349 of 652 BBB-negative molecules (53.5%) as BBB-positive. It missed 115 of 909 BBB-positive molecules (12.7%). So the model is much weaker at spotting molecules that do not cross the barrier, and a reasonable ROC-AUC hides this.

This highlights that a reasonable ROC-AUC does not mean every individual prediction is correct.

### 5.6 Known-compound check

Seven selected compounds were checked using the trained Random Forest model.

All seven predictions matched their expected BBB classifications.

However, six of these molecules were already present in the original dataset. Therefore, this was treated as a sanity check rather than independent external validation.

L-DOPA was an interesting case because its predicted BBB-positive probability was only 0.53. This also illustrates why basic molecular descriptors alone may not capture the full biological behaviour of a molecule.

## 6. Limitations

There are several limitations to this project.

- **Dataset variability:** B3DB combines measurements from different experimental studies and methods, which may introduce uncertainty in the labels.
- **Limited molecular information:** The model uses only eight basic physicochemical descriptors. It does not directly represent all the biological processes involved in BBB transport.
- **Active transport and efflux:** Some molecules can be transported across the BBB or actively pumped back out. These mechanisms are not directly captured by the descriptors used here.
- **Binary classification:** The model predicts BBB-positive or BBB-negative labels. It does not describe the actual degree of brain penetration.
- **Scaffold evaluation:** Scaffold splitting provides a more challenging evaluation, but it is not a substitute for testing on a completely independent external dataset.
- **Known-compound check:** Most selected compounds were already present in the original dataset, so these predictions cannot be considered independent validation.
- **Weak on BBB-negative molecules:** About half of the BBB-negative molecules in the scaffold test set were predicted as BBB-positive, so the model should not be used to rule molecules in.

This project is an exploratory study using a public dataset. It is not a novel prediction method or an experimentally validated drug-screening system.

## 7. Technologies Used

- Python
- Google Colab
- RDKit
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## 8. Running the Project

The notebook can be opened using Google Colab.

1. Download or clone this repository.
2. Open `BBB_Permeability_Prediction.ipynb` in Google Colab.
3. Run the installation cell at the beginning.
4. Execute the notebook cells sequentially.

The notebook downloads the public B3DB classification dataset and performs the cleaning, descriptor calculation, model training, evaluation, feature ablation and visualisation.

The figures and result tables are generated during execution.

## 9. References

Meng, F., Xi, Y., Huang, J., & Ayers, P. W. (2021). A curated diverse molecular database of blood-brain barrier permeability with chemical descriptors. *Scientific Data, 8*, 289.

https://doi.org/10.1038/s41597-021-01069-5
