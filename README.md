# Two-stage drone RF classifier

We use the [Noisy Drone RF Signal Classification dataset](https://www.kaggle.com/datasets/sgluege/noisy-drone-rf-signal-classification) to distinguish six drone controller types from background noise and measure how accurately we can identify each controller as noise increases.

## Model versions

- [V1](418_Project_V1.ipynb) uses a single logistic regression model with 10 spectrogram features to predict one of seven classes, including noise.
- [V2.0](418_Project_V2_0.ipynb) uses the same 10 features in two logistic regression models. The first separates signals from noise. The second identifies the controller.
- [V2.1](418_Project_V2_1.ipynb) keeps both logistic regression stages and expands the input to 46 features from the spectrogram and raw I/Q samples.
- [V3](418_Project_V3.ipynb) uses the same 46 features and keeps logistic regression for signal detection. A 100-tree random forest identifies the controller in the second stage.

## Retrain and evaluate V3 in Google Colab

1. Download and extract `dataset.pt` from the dataset linked above. We used **Version 1** for the saved results. You can also use **Version 2**, which is over **100 GB**.
2. Create `My Drive/Colab Notebooks/418/Project/` in Google Drive and upload `dataset.pt` there.
3. Download [418_Project_V3.ipynb](418_Project_V3.ipynb) from this repository. In Google Colab, choose **File → Upload notebook** and select the file.
4. Run the first code cell and allow access to Google Drive. It trains both stages and saves the models in the project folder.
5. Run the next two cells in order to evaluate the full model on the test split and plot the confusion matrices. The last two cells show how performance changes at different signal-to-noise ratios.

The [saved V3 results](results/plots/v3_overall_row_normalized.png) show 89.10% accuracy on the full test split. Some test rows were also used to train the second stage, so this score may overestimate performance on unseen data.
