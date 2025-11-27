# Penguins Classification

This project implements a K-Nearest Neighbors (KNN) classifier to predict the species of penguins based on physical measurements.

<img width="364" height="240" alt="Screenshot 2025-11-27 at 4 52 37 PM" src="https://github.com/user-attachments/assets/846f3e7c-ad02-4e0b-9629-d5385fabf3c4" />


##  Dataset

The dataset used is the **Palmer Penguins** dataset, which includes the following features:
*   `bill_length_mm`: Length of the bill (culmen).
*   `bill_depth_mm`: Depth of the bill.
*   `flipper_length_mm`: Length of the flipper.
*   `body_mass_g`: Body mass in grams.
*   `species`: Target variable (Adelie, Chinstrap, Gentoo).

<img width="686" height="425" alt="Screenshot 2025-11-27 at 4 54 16 PM" src="https://github.com/user-attachments/assets/52007ac9-384b-408c-9a77-85871b875707" />


##  Methodology

1.  **Data Cleaning**: 
    *   Selected relevant numerical features.
   
2.  **Preprocessing**:
    *   Features were scaled using `StandardScaler` to ensure distance metrics in KNN are not biased by variable scales.
3.  **Modeling**:
    *   **Algorithm**: K-Nearest Neighbors (KNN).
    *   **Hyperparameters**: `n_neighbors=20`.
4.  **Evaluation**:
    *   Split data into Training, Validation, and Test sets.
    *   Evaluated using Accuracy, Confusion Matrix, and Classification Report.

##  Results

*   **Validation Accuracy**: ~98.5%
*   **Test Accuracy**: ~97.0%

### Confusion Matrix (Test Set)
<img width="1318" height="935" alt="image" src="https://github.com/user-attachments/assets/c9c25f77-9d1d-487f-90da-31747997cf2f" />


The model achieved high accuracy with very few misclassifications:
*   **Adelie**: 30 correctly classified.
*   **Gentoo**: 24 correctly classified.
*   **Chinstrap**: 11 correctly classified (2 misclassified as Adelie).

### Visualizations
Here are some visualizations from the analysis:
<img width="1111" height="986" alt="image" src="https://github.com/user-attachments/assets/c5e51f28-fdc6-4a73-876a-b67ddd5fe388" />
*Pairplot showing relationships between features*

<img width="643" height="534" alt="image" src="https://github.com/user-attachments/assets/05986f71-cf36-42af-ae81-249c34f70512" />
*coorelation heatmap* 
