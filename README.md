# Face Detection and Clustering using Distance-Based Methods

## Aim
The objective of this project is to detect faces from a group image and analyse similarities between detected faces using distance-based machine learning techniques. The workflow involves face detection, feature extraction, clustering using K-Means, and visualisation of results.

---

## Methodology

### 1. Image Pre-processing
- The input image was loaded using OpenCV.
- The image was converted into grayscale to improve face detection efficiency.

### 2. Face Detection
- Haar Cascade Classifier was used to identify facial regions.
- Bounding boxes were drawn around detected faces.
- Post-processing filters were applied to reduce false detections.

### 3. Feature Extraction
- The detected face regions were converted into HSV colour space.
- Mean Hue and Saturation values were extracted as features representing each face.

### 4. Clustering
- K-Means clustering was applied to group faces based on colour similarity.
- Distance-based comparison allowed similar faces to be grouped together.

### 5. Visualisation
- Scatter plots were generated to visualise clusters.
- Face thumbnails were plotted as markers using matplotlib.

---

## Key Findings
- Haar cascade successfully detected multiple faces in the group image.
- Hue and Saturation features provided a simple yet effective representation for clustering.
- K-Means grouped faces into visually similar clusters.
- Post-processing significantly reduced false positives from background objects.

---

## Visualisations

### Face Detection Output
Face Detection Result
<img width="552" height="379" alt="image" src="https://github.com/user-attachments/assets/74188d4e-8ebc-40fb-bfb6-aca44a64a786" />


### Hue vs Saturation Cluster Plot
Cluster Visualisation
<img width="1005" height="545" alt="image" src="https://github.com/user-attachments/assets/7b2f2dd1-58e3-43fd-97c5-4b3f0c52ebe7" />
<img width="1005" height="545" alt="image" src="https://github.com/user-attachments/assets/9bc637cc-bee8-4b7b-b296-d3b3a757e2ee" />


### Template Face Classification
Template Classification
<img width="1005" height="545" alt="image" src="https://github.com/user-attachments/assets/b63e0607-99cc-4cb5-80d4-b83e231a6194" />
<img width="1005" height="545" alt="image" src="https://github.com/user-attachments/assets/c05c98bd-601f-400b-bddc-373a54de1198" />

---

## Results and Observations
- Approximately 24–30 valid faces were detected after filtering.
- Some false detections occurred due to complex backgrounds, which were reduced using size and position constraints.
- Distance-based clustering effectively separated faces into distinct groups.

---

## Conclusion
This project demonstrates how classical computer vision techniques combined with distance-based machine learning can be used to analyse group images. While Haar cascades are fast and easy to implement, they may produce false detections in complex scenes. Feature extraction and clustering provided meaningful visual insights into face similarity patterns.

Future improvements could include:
- Using deep learning based face detectors for higher accuracy.
- Extracting more advanced facial features instead of simple colour statistics.

---

## Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib
- Scikit-Learn (K-Means)

---

## MLPR Lab 5 – Face Detection and Clustering Assignment
