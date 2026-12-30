AI4BD Research Assessment: Handwritten Digit Recognition Under Noisy Conditions

1. Project Overview

This project investigates how a lightweight machine-learning model can maintain reliable handwritten digit recognition when input images contain noise.

The experiment compares a baseline Logistic Regression model with an improved model trained using noise-augmented images.

2. Research Question

Can a lightweight Logistic Regression model maintain reliable handwritten digit recognition when input images contain different levels of noise?

3. Hypothesis

Training the Logistic Regression model with noise-augmented images will improve its robustness and help it maintain better prediction accuracy on noisy handwritten digit images compared with the baseline model.

4. Dataset

The experiment uses the handwritten digits dataset available in Scikit-learn.

- Total images: 1,797
- Number of classes: 10 (digits 0–9)
- Image dimensions: 8 × 8 pixels
- Features per image: 64

The dataset was divided into:

- Training: 60% (1,077 images)
- Validation: 20% (360 images)
- Testing: 20% (360 images)

Stratified sampling was used to maintain class representation.

5. Methodology

1. Loaded and prepared the handwritten digits dataset.
2. Developed a baseline Logistic Regression model using StandardScaler.
3. Introduced Gaussian noise to simulate unclear input images.
4. Created an improved model using both clean and noise-augmented training images.
5. Compared both models on clean and noisy validation and test data.
6. Evaluated prediction confidence and selected a confidence threshold of 0.70.
7. Developed a reusable inference function with input validation and ACCEPT/REVIEW decisions.
8. Examined prediction errors and measured inference latency.

6. Experimental Results

Test Accuracy

Model| Clean Data| Noisy Data
Baseline| 95.83%| 54.44%
Improved| 94.44%| 82.78%

The improved model increased noisy test accuracy by 28.33 percentage points compared with the baseline model.

Performance at Different Noise Levels

Noise Level| Baseline| Improved
0.0| 95.83%| 94.44%
0.1| 90.83%| 93.89%
0.2| 76.94%| 90.00%
0.3| 54.44%| 82.78%
0.4| 38.33%| 73.61%
0.5| 28.61%| 57.50%

These results show that noise-augmented training improved the model's performance under different noisy conditions.

7. Confidence-Based Decision System

A reusable Python function named "predict_digit(image)" was developed.

It:

- Accepts an 8 × 8 image.
- Predicts the handwritten digit.
- Returns a confidence score.
- Returns ACCEPT when confidence is at least 70%.
- Returns REVIEW when confidence is below 70%.
- Handles invalid input dimensions and pixel values.

Threshold Analysis

A 70% confidence threshold was selected using validation results.

At this threshold:

- Accepted prediction accuracy: 97.98%
- Coverage: 96.11%

8. Failure Analysis

The experiment identified 62 incorrect predictions on the noisy test set.

Examples include:

- Case ID 28: Actual digit 8, predicted digit 7, confidence 85.96%.
- Case ID 31: Actual digit 9, predicted digit 1, confidence 98.14%.
- Case ID 69: Actual digit 9, predicted digit 7, confidence 93.48%.

These examples demonstrate that high confidence does not always guarantee a correct prediction.

9. Inference Latency

The average inference latency was approximately 0.672 milliseconds per image.

This indicates that the lightweight model can make predictions quickly in the tested environment.

10. Limitations

- The dataset contains relatively small 8 × 8 pixel images.
- Only one handwritten digit dataset was used.
- The experiment focused on Gaussian noise.
- Logistic Regression may not capture complex image patterns as effectively as more advanced models.
- High confidence scores do not always indicate correct predictions.

11. Conclusion

The experiment demonstrates that noise-augmented training can improve the robustness of a lightweight Logistic Regression model.

Although the improved model showed slightly lower accuracy on clean test images, it performed considerably better on noisy images.

The confidence-based decision system also provides a practical way to identify uncertain predictions for further review.

12. AI Use Disclosure

AI tools were used to support learning, understand Python concepts, troubleshoot coding issues, and improve the research documentation. The experiments were run in Google Colab, and the resulting outputs were examined and used in the analysis.

13. Research Reference

LeCun, Y., Bottou, L., Bengio, Y., & Haffner, P. (1998). Gradient-Based Learning Applied to Document Recognition. Proceedings of the IEEE, 86(11), 2278–2324.

https://doi.org/10.1109/5.726791

14. Project Notebook

The complete Python implementation, experiments, visualizations, and results are available in the Jupyter Notebook included in this repository.
