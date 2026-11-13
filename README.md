Analysis code for the development and validation of machine-learning models based on MALDI-TOF serum peptide profiles for cholangiocarcinoma (CCA).
## Analysis packages

| Archive | Purpose |
| --- | --- |
| [CCA_NestedCV.zip](./CCA_NestedCV.zip) | Nested cross-validation in the development set |
| [CCA_ML__Tune.zip](./CCA_ML__Tune.zip) | Hyperparameter tuning and final model fitting |
| [CCA_ML__Test_model.zip](./CCA_ML__Test_model.zip) | Evaluation of locked models in the validation set |
| [CCA_ML_Calibration.zip](./CCA_ML_Calibration.zip) | Assessment of predicted probability calibration |
| [CCA_ML_Multiclass.zip](./CCA_ML_Multiclass.zip) | Multiclass model development |
| [CCA_ML__Multiclass-test.zip](./CCA_ML__Multiclass-test.zip) | Multiclass model validation |
| [CCA_Conventional_MultiTask_.zip](./CCA_Conventional_MultiTask_.zip) | Conventional biomarker analyses across classification tasks |
| [CCA_ML_Stacking.zip](./CCA_ML_Stacking.zip) | Stacked-model analysis |
| [CCA_Stacking_ThreeWay_intregation.zip](./CCA_Stacking_ThreeWay_intregation.zip) | Comparison of the peptidomic model alone, conventional variables alone, and their combination |
| [CCA_NestedCV-and-restore_raw_data.rar](./CCA_NestedCV-and-restore_raw_data.rar) | Archive for data restoration and nested cross-validation |

## Running the analyses

Download and extract the archive for the analysis of interest. Review its scripts and any accompanying instructions for software dependencies and input formats.

For binary classification, start with nested cross-validation and final model fitting in the development set. Then evaluate the locked model using the original validation set. For multiclass classification, use the multiclass development package before the multiclass validation package.
