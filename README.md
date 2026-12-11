# EXP08
### NAME : SWETHA K
### REG NO. : 212225040450
# THRESHOLDING
## Aim
To segment the image using global thresholding, adaptive thresholding and Otsu's thresholding using python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV

## Algorithm

### Step1:
Load the necessary packages

### Step2:
Read the Image and convert to grayscale

### Step3:
Use Global thresholding to segment the image.

### Step4:
Use Adaptive thresholding to segment the image.

### Step5:
Use Otsu's method to segment the image and display the results.


## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = cv2.imread('images.jpg.jpeg')

if image is None:
    raise FileNotFoundError("image.jpg was not found. Place image.jpg in the same folder as this notebook.")
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

plt.figure(figsize=(6,5))
plt.imshow(gray, cmap='gray')
plt.title('Grayscale Image')
plt.axis('off')
plt.show()
threshold_value = 127
_, global_threshold = cv2.threshold(
    gray,
    threshold_value,
    255,
    cv2.THRESH_BINARY
)

plt.figure(figsize=(6,5))
plt.imshow(global_threshold, cmap='gray')
plt.title('Global Thresholding')
plt.axis('off')
plt.show()
# Step 5: Adaptive Mean Thresholding
adaptive_mean = cv2.adaptiveThreshold(
    gray,
    255,
    cv2.ADAPTIVE_THRESH_MEAN_C,
    cv2.THRESH_BINARY,
    11,
    2
)

# Adaptive Gaussian Thresholding
adaptive_gaussian = cv2.adaptiveThreshold(
    gray,
    255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11,
    2
)

plt.figure(figsize=(12,5))

plt.subplot(1,2,1)
plt.imshow(adaptive_mean, cmap='gray')
plt.title('Adaptive Mean Thresholding')
plt.axis('off')

plt.subplot(1,2,2)
plt.imshow(adaptive_gaussian, cmap='gray')
plt.title('Adaptive Gaussian Thresholding')
plt.axis('off')

plt.tight_layout()
plt.show()
# Step 6: Otsu's Thresholding
otsu_threshold_value, otsu_threshold = cv2.threshold(
    gray,
    0,
    255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)

print("Otsu's Optimal Threshold Value:", otsu_threshold_value)

plt.figure(figsize=(6,5))
plt.imshow(otsu_threshold, cmap='gray')
plt.title("Otsu's Thresholding")
plt.axis('off')
plt.show()
# Step 7: Compare all thresholding methods
plt.figure(figsize=(15,10))

plt.subplot(2,3,1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title('Original Image')
plt.axis('off')

plt.subplot(2,3,2)
plt.imshow(gray, cmap='gray')
plt.title('Grayscale Image')
plt.axis('off')

plt.subplot(2,3,3)
plt.imshow(global_threshold, cmap='gray')
plt.title('Global Thresholding')
plt.axis('off')

plt.subplot(2,3,4)
plt.imshow(adaptive_mean, cmap='gray')
plt.title('Adaptive Mean Thresholding')
plt.axis('off')

plt.subplot(2,3,5)
plt.imshow(adaptive_gaussian, cmap='gray')
plt.title('Adaptive Gaussian Thresholding')
plt.axis('off')

plt.subplot(2,3,6)
plt.imshow(otsu_threshold, cmap='gray')
plt.title("Otsu's Thresholding")
plt.axis('off')

plt.tight_layout()
plt.show()

```
## Output

### Original Image
<img width="475" height="480" alt="image" src="https://github.com/user-attachments/assets/d518a9de-e82b-4ca9-9fee-514e7f0e680d" />


### Global Thresholding
<img width="492" height="513" alt="image" src="https://github.com/user-attachments/assets/e6828c2b-e7a8-4c4c-bf7a-1d1b105e4a98" />


### Adaptive Thresholding
<img width="1290" height="606" alt="image" src="https://github.com/user-attachments/assets/c30f36dc-41c6-40af-9b74-f6b10a22d462" />


### Optimum Global Thesholding using Otsu's Method
<img width="480" height="510" alt="image" src="https://github.com/user-attachments/assets/99deb91d-d9bd-452a-b059-9c865e3f0959" />


## Result
Thus the images are segmented using global thresholding, adaptive thresholding and optimum global thresholding using python and OpenCV.
