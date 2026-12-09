# Audio-Visual Multimodal Emotion Recognition

## 1. Project Overview

This project explores emotion analysis using two complementary modalities: facial images and speech audio. It combines visual information from facial expressions with acoustic information from speech to investigate multimodal emotion representation and classification.

The implementation uses handcrafted feature extraction techniques, statistical analysis, probability-based experiments, regression methods, and classical machine-learning models.

The primary objective is to understand how meaningful features can be extracted independently from images and audio, analysed statistically, and combined for multimodal emotion recognition.

## 2. Dataset Description

The project uses the following datasets:

### FER2013 – Facial Expression Dataset

FER2013 is used for facial image analysis and emotion-related visual feature extraction.

- Contains facial expression images.
- Used for image metadata inspection and exploratory analysis.
- Serves as the source for visual feature extraction.

### RAVDESS – Audio-Visual Emotion Dataset

RAVDESS is used for speech and audio-based emotion analysis.

- Contains emotional speech recordings.
- Provides audio samples associated with different emotional categories.
- Used for audio feature extraction and acoustic analysis.

**Note:** The datasets are not included in this repository. They must be downloaded separately and placed in the expected directory structure before executing the notebook.

## 3. Data Loading and Preprocessing

The initial stage focuses on loading the datasets, understanding their structure, and preparing the data for further analysis.

The following activities are performed:

- Loading FER2013 and RAVDESS metadata.
- Inspecting dataset dimensions and available attributes.
- Processing image and audio samples.
- Preparing data for feature extraction.
- Applying the preprocessing operations implemented in the notebook.

The inspected metadata contains 28,709 FER2013 records and 2,880 RAVDESS records.

## 4. Image Feature Extraction

Visual information is represented using handcrafted image-processing techniques.

The following features are extracted:

- **Intensity Histogram:** Represents the distribution of pixel intensity values.
- **Local Binary Patterns (LBP):** Captures local texture information.
- **Sobel Features:** Extracts edge and gradient information.
- **Histogram of Oriented Gradients (HOG):** Represents local shape and gradient patterns.

The extracted image features are combined into a feature representation of 512 dimensions.

These features provide different perspectives on facial appearance, texture, edges, and structural information.

## 5. Audio Feature Extraction

Audio recordings are analysed using signal-processing and audio-feature extraction techniques.

The implementation explores:

- **Zero-Crossing Rate (ZCR):** Measures how frequently an audio signal changes sign.
- **Spectrogram:** Represents the frequency content of an audio signal over time.
- **Mel Spectrogram:** Represents spectral information on the perceptually motivated Mel frequency scale.
- **Log-Mel Spectrogram:** Provides a logarithmic representation of Mel spectral energies.
- **Mel-Frequency Cepstral Coefficients (MFCC):** Captures compact representations of the spectral characteristics of audio.

The aggregated audio feature representation contains 26 dimensions.

These features help describe the acoustic characteristics of emotional speech.

## 6. Exploratory Data Analysis

Exploratory analysis is performed to understand the characteristics and distribution of the datasets and extracted features.

The analysis includes:

- Examining representative image and audio samples.
- Analysing emotion-class distributions.
- Studying audio duration characteristics.
- Comparing statistical distributions.
- Applying Kolmogorov–Smirnov (KS) tests for distribution comparison.

This stage provides insights into the underlying data and helps identify variations and potential irregularities.

## 7. Probability Analysis and Empirical Risk Minimization

This section investigates probability distributions, expected values, and empirical risk.

The implemented experiments include:

- Computing joint probability distributions.
- Computing conditional probability distributions.
- Verifying probability normalization.
- Calculating expected values.
- Comparing empirical risk with expected risk.
- Analysing risk differences for different sample sizes.
- Studying polynomial model behaviour using Mean Squared Error (MSE).

These experiments provide a statistical foundation for understanding data distributions and model evaluation.

## 8. Linear Regression and Ridge Regression

Linear regression techniques are explored to understand model fitting, parameter estimation, and regularization.

The implementation includes:

- Solving linear systems for regression parameters.
- Analysing matrix condition numbers.
- Working with multivariate feature representations.
- Evaluating regression performance using training MSE.
- Applying Ridge Regression with different regularization parameters.

The experiments demonstrate how regularization influences model behaviour and helps control the effect of large parameter values.

## 9. Multimodal Feature Fusion and Emotion Classification

The final experimental stage combines information from both modalities.

### Feature Fusion

Image and audio feature vectors are combined to form a joint multimodal representation.

The combined feature vector contains:

- 512 visual features.
- 26 audio features.
- 538 total features.

### Classification

A One-vs-Rest (OvR) classification approach is implemented for seven emotion categories:

- Angry
- Disgust
- Fearful
- Happy
- Neutral
- Sad
- Surprised

The experiments include:

- Constructing paired audio-image samples.
- Combining visual and acoustic features.
- Training a One-vs-Rest classifier.
- Evaluating classification accuracy.
- Performing 5-fold cross-validation to investigate regularization parameters.

## 10. Experimental Results

The multimodal classification experiment uses a small paired dataset containing 70 audio-image samples, with 10 samples for each of the seven emotion categories.

| Evaluation Metric | Result |
|---|---:|
| Paired audio-image samples | 70 |
| Number of emotion classes | 7 |
| Combined feature dimensions | 538 |
| One-vs-Rest weight matrix | 539 × 7 |
| Test accuracy | 35.71% |
| Chance-level accuracy | 14.29% |
| Best regularization parameter (λ) | 10.0 |

The test accuracy is higher than the chance-level baseline in this experiment.

**Experimental limitation:** The classification results are based on a small 70-sample paired dataset. They should not be interpreted as representative of full-dataset performance or as evidence of a production-ready emotion-recognition system.

## 11. Technologies and Libraries

The project uses the following tools and libraries:

- **Python** – Core programming language.
- **NumPy** – Numerical computation and array operations.
- **Pandas** – Dataset loading and manipulation.
- **Matplotlib** – Data visualization.
- **OpenCV** – Image processing.
- **Librosa** – Audio processing and feature extraction.
- **SciPy** – Statistical analysis and signal-processing utilities.
- **Jupyter Notebook** – Interactive implementation and experimentation.

## 12. Repository Structure

```text
multimodal-emotion-recognition/
├── MT26030_a1.ipynb
└── README.md
```

## 13. Installation and Execution

### Clone the Repository

```bash
git clone https://github.com/Arush-0/multimodal-emotion-recognition.git
cd multimodal-emotion-recognition
```

### Install Dependencies

```bash
pip install numpy pandas matplotlib opencv-python librosa scipy jupyter
```

### Prepare the Datasets

Download FER2013 and RAVDESS separately and arrange the extracted files according to the paths expected by the notebook.

The notebook uses data paths such as:

```text
data/
├── fer2013/
└── ravdess/
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `MT26030_a1.ipynb` and execute the notebook cells.

## 14. Conclusion

This project demonstrates a complete experimental workflow for audio-visual emotion analysis, beginning with dataset inspection and preprocessing and progressing through handcrafted feature extraction, exploratory analysis, statistical experiments, regression, and multimodal classification.

It provides practical exposure to image processing, audio signal analysis, statistical learning, feature engineering, and multimodal machine learning.

The experiments also highlight the importance of dataset size, feature representation, model selection, and evaluation when developing emotion-recognition systems.

## Author

**Arush Samanth**  
M.Tech, Computer Science and Engineering  
IIIT Delhi
