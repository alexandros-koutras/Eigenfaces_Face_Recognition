# Eigenfaces_Face_Recognition


---


## 💡 Overview

This repository contains the implementation of the Eigenfaces method, which combines Principal Component Analysis (PCA) for feature extraction with a Nearest Neighbor classifier for face recognition.


---


## ⚙️ Features

- **Image Loading**: A function loadImages(path, set_number) is implemented to read and vectorize images.
- **Reconstruction Analysis**: Training Eigenfaces with a fixed d and calculating the average reconstruction error for varying values of d.
- **Visualization**: Displaying the 9 principal Eigenfaces (top eigenvectors) as images and commenting on what they represent.
- **Performance Evaluation**: Training Eigenfaces for 10 different $d$ values in a range and discussing how performance changes across the sets and selecting the optimal d value for the model.
- **Reconstruction Quality**: Visualizing and commenting on the quality of reconstruction for a random image from each set using the selected optimal d.


---


## 🧰 Technologies Used & Libraries
- **Language**: Python 3
- **Framework**: Jupyter Notebook  
- **Matrix Handling/ Numerical Operations**: numpy
- **Visualization**: matplotlib
