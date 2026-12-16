# Results from the 50-epoch run

The best validation accuracy was **89.86%** at epoch 12. The selected checkpoint classified **265 of 295 test images correctly (89.83%)**. An independent pass using the same checkpoint and split confirmed the notebook accuracy.

| Actual label | Predicted COVID | Predicted non-COVID |
|---|---:|---:|
| COVID | 123 | 17 |
| Non-COVID | 13 | 142 |

The notebook uses label 1 for non-COVID. The following measures treat COVID as positive, using the complement of the model output for ROC AUC.

| Metric | Value |
|---|---:|
| COVID precision | 90.44% |
| COVID recall | 87.86% |
| Specificity | 91.61% |
| ROC AUC | 0.9685 |

![Accuracy over 50 epochs](accuracy.png)

## Scope

The 3,000 files comprised 2,927 distinct pixel arrays. The split used 2,419 training, 286 validation and 295 test images. The test set included 287 distinct pixel arrays. Exact pixel duplicates and recognised rotations stayed in one split. These are image-level results on previously augmented data. Patient IDs were unavailable, so independence by patient cannot be established. This experiment provides no clinical validation.

Training resumed after epochs 8, 36 and 48 using Keras BackupAndRestore. The CSV combines all completed epochs. Random initialisation and shuffling can affect a new run. The separate best.keras file expects an RGB batch resized to 200 × 200 with values scaled to [0, 1]. Scores above 0.5 predict non-COVID.
