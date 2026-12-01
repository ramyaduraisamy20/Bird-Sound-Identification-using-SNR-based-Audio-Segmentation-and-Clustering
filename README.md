
# Bird Sound Detection Using Audio Signal Processing and Unsupervised Learning

An automated bioacoustic analysis framework that combines **digital signal processing, SNR-based audio segmentation, and unsupervised machine learning** to identify potential bird vocalizations from noisy forest recordings.

## Overview

Identifying bird vocalizations in natural environments is challenging due to overlapping environmental sounds such as wind, rain, insects, and other background noise.

This project develops a multi-stage audio processing framework to isolate potential bird calls and analyze their acoustic characteristics using signal processing and clustering techniques.

The framework is evaluated using approximately **two years of bird sound recordings collected from a Cambodian forest biodiversity hotspot**.

## Methodology

### 1. Audio Preprocessing

Raw WAV recordings are processed to reduce environmental noise and improve signal quality.

- Bandpass filtering using a 4th-order Butterworth filter.
- Selected frequency range: 2,000–3,000 Hz.
- Implemented using SciPy and Librosa.

### 2. SNR-Based Audio Segmentation

Signal-to-Noise Ratio (SNR) is used to identify meaningful audio segments while filtering out silent and low-SNR portions.

- Audio is divided into overlapping frames.
- SNR values are calculated for individual frames.
- 10th and 90th percentile thresholds are used for adaptive threshold analysis.
- Start and end timestamps are extracted for detected segments.

### 3. MFCC Feature Extraction

Mel-Frequency Cepstral Coefficients (MFCCs) are extracted to represent the acoustic characteristics of each audio segment.

- Extracted 13 MFCC coefficients.
- Calculated mean and standard deviation for each coefficient.
- Generated 26-dimensional feature vectors for clustering.

### 4. K-Means Clustering

K-Means clustering is applied to standardized acoustic features to group similar audio segments.

- Feature standardization using StandardScaler.
- Optimal cluster configuration selected through Silhouette Score analysis.
- Six clusters explored.
- PCA used for dimensionality reduction and visualization.

### 5. Secondary Clustering

A candidate bird-sound cluster identified through manual auditory inspection is further investigated to explore acoustic similarities.

- DBSCAN clustering.
- Epsilon (eps): 0.5.
- Minimum samples: 2.
- PCA-based visualization of cluster distributions.

### 6. Evaluation

Clustering performance is examined using:

- Silhouette Score.
- PCA visualizations.
- Cluster distribution analysis.
- Manual auditory inspection.

**K-Means Silhouette Score: 0.24**

## Results

| Parameter | Description |
|---|---|
| Dataset | Cambodian forest recordings |
| Recording period | Approximately 2 years |
| Audio format | WAV |
| Initial clustering | K-Means |
| Number of clusters | 6 |
| Acoustic features | 26-dimensional MFCC statistics |
| Secondary clustering | DBSCAN |
| Dimensionality reduction | PCA |
| Silhouette Score | 0.24 |

## Technology Stack

- **Programming:** Python
- **Audio Processing:** Librosa, SoundFile
- **Signal Processing:** SciPy
- **Data Manipulation:** NumPy, Pandas
- **Machine Learning:** Scikit-learn
- **Feature Extraction:** MFCC
- **Clustering:** K-Means, DBSCAN
- **Visualization:** Matplotlib, Seaborn

## Key Technical Contributions

- Developed an integrated audio processing and unsupervised learning pipeline.
- Implemented SNR-based segmentation for extracting potential bird vocalizations.
- Engineered acoustic feature representations using MFCC statistical descriptors.
- Applied multi-stage clustering to investigate bird-sound patterns.
- Used PCA to visualize high-dimensional acoustic feature distributions.

## Limitations

- The dataset does not contain annotations for individual bird species.
- Initial bird-sound cluster identification involves manual auditory inspection.
- The selected frequency range may exclude vocalizations outside the filtering band.
- The Silhouette Score indicates scope for improving cluster separation.
- The framework identifies potential bird-sound segments rather than performing confirmed species-level classification.

## Future Improvements

- Explore Mel Spectrograms and additional acoustic features.
- Investigate CNN-based bird-call classification.
- Experiment with alternative clustering algorithms.
- Incorporate annotated datasets for supervised species identification.
- Explore real-time bioacoustic monitoring.

## Applications

- Biodiversity monitoring.
- Wildlife conservation.
- Ecological research.
- Automated acoustic surveillance.
