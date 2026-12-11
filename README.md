# EXP_09
# Implementation of Erosion and Dilation Using OpenCV

## Aim

To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

The program performs the following operations:

- Image Erosion
- Image Dilation

## Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:

Create a blank image using NumPy.

### Step 3:

Insert text onto the image using OpenCV's text drawing function.

### Step 4:

Display the original image.

### Step 5:

Create a structuring element (kernel) of suitable size.

### Step 6: Image Erosion

- Apply the erosion operation using the created kernel.
- Remove pixels from the boundaries of foreground objects.
- Display the eroded image.

### Step 7: Image Dilation

- Apply the dilation operation using the same kernel.
- Add pixels to the boundaries of foreground objects.
- Display the dilated image.

### Step 8:

Compare the original, eroded, and dilated images.

## Program

```PY
import cv2
import numpy as np
import matplotlib.pyplot as plt
image = np.zeros((300, 600), dtype=np.uint8)
cv2.putText(
    image,
    'MORPHOLOGY',
    (50, 170),
    cv2.FONT_HERSHEY_SIMPLEX,
    2,
    255,
    5,
    cv2.LINE_AA
)
kernel = np.ones((5, 5), np.uint8)
print(kernel)
eroded_image = cv2.erode(image, kernel, iterations=1)

plt.figure(figsize=(10, 4))
plt.imshow(eroded_image, cmap='gray')
plt.title('Eroded Image')
plt.axis('off')
plt.show()
dilated_image = cv2.dilate(image, kernel, iterations=1)

plt.figure(figsize=(10, 4))
plt.imshow(dilated_image, cmap='gray')
plt.title('Dilated Image')
plt.axis('off')
plt.show()
plt.figure(figsize=(15, 5))

plt.subplot(1, 3, 1)
plt.imshow(image, cmap='gray')
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(eroded_image, cmap='gray')
plt.title('Eroded Image')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(dilated_image, cmap='gray')
plt.title('Dilated Image')
plt.axis('off')

plt.tight_layout()
plt.show()
```


## Developed By

**Name:** PRIYANKA P

**Register No:** 21224230212

## Output

### Original Image

- A text image containing characters is displayed.
- The image serves as the input for morphological processing.

<img width="446" height="252" alt="image" src="https://github.com/user-attachments/assets/84601304-3d32-4d40-9052-946206e8c30d" />


### Erosion

- Original image is displayed.
- Eroded image is displayed.
- The thickness of the characters is reduced.
- Object boundaries shrink inward.

<img width="457" height="257" alt="image" src="https://github.com/user-attachments/assets/c15c772a-4ba5-4e50-8c4b-7c0717521962" />


### Dilation

- Original image is displayed.
- Dilated image is displayed.
- The thickness of the characters increases.
- Object boundaries expand outward.

<img width="452" height="253" alt="image" src="https://github.com/user-attachments/assets/01bfb6c3-5bbc-4986-bf13-abea86e3bc55" />


## Result

Thus, the morphological operations **Erosion** and **Dilation** are successfully implemented using OpenCV.
