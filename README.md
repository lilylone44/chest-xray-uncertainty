# When should a chest X-ray model say "I'm not sure"?

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lilylone44/chest-xray-uncertainty/blob/main/xray_not_sure.ipynb)

Three models look for pneumonia in small chest X-rays. Each one may skip the cases it is least sure about. The question is how much safer that makes it.

**Short answer:** somewhat, but less than it promises. Cut-offs that kept errors at or below 1% on validation data gave 9% to 12% errors on the test set.

It is a learning project, not a medical tool.

## Results on the test set

| | Logistic regression | Small CNN | ResNet-18 |
|---|---|---|---|
| Accuracy, all cases | 84.9% | 85.5% | 85.3% |
| AUC | 0.927 | 0.964 | 0.961 |
| Sensitivity | 99.0% | 99.6% | 99.7% |
| Specificity | 61.5% | 62.1% | 61.3% |
| Cases answered at the chosen cut-off | 77.2% | 91.7% | 83.5% |
| Errors among answered cases | 9.1% | 11.5% | 9.3% |

The CNN and ResNet-18 numbers are averages of three runs with different random seeds.

![Errors fall as the models skip more cases](skipping.png)

- Skipping lowers the error for every model, but none comes close to the 1% target at its chosen cut-off.
- The models call about 4 in 10 normal test images pneumonia. At the chosen cut-offs, every remaining mistake was a false alarm.
- Temperature scaling did not fix the overconfidence on the test set.
- The networks were no more accurate than logistic regression, but they had a higher AUC.

## Method

1. Remove training images that also appear in the validation or test set (10 images).
2. Train logistic regression, a small CNN from scratch, and a ResNet-18 pretrained on ImageNet.
3. Choose the settings, best epoch, temperature and cut-off on the validation set.
4. Score the test set with everything fixed.

## Run it

Open `xray_not_sure.ipynb` in [Google Colab](https://colab.research.google.com) and choose **Runtime > Run all**. It takes about 5 minutes on a 4-core CPU, and a GPU is optional. The data downloads by itself. Small differences in the numbers are normal on other hardware.

To run it on your own computer, install the packages in `requirements.txt` first.

## Limits

- The images are 28 x 28 pixels, and all of them show children.
- The same 524 validation images were used for several choices, so validation results look better than they are.
- There are only three seeds and one test set. The project does not show why normal test images are harder.

## Data

PneumoniaMNIST from [MedMNIST v2](https://medmnist.com), CC BY 4.0. Yang et al., "MedMNIST v2: A large-scale lightweight benchmark for 2D and 3D biomedical image classification", *Scientific Data*, 2023.

Parts of the code were written with AI assistance. I ran the experiments, checked the results and wrote up the conclusions.
