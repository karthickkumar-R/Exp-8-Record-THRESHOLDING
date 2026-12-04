# Exp-8-Record-THRESHOLDING

## Name   : Karthickkumar R
## Reg No : 212223040087

# Aim:
To perform image segmentation using Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding methods in Python using OpenCV.

# Software Used:
* Programming Language:Python 3
* Libraries: OpenCV (cv2), NumPy (numpy), Matplotlib (matplotlib)
* Environment: Jupyter Notebook

# Algorithm
* Start the program.
* Import the required libraries (cv2, numpy, and matplotlib.pyplot).
* Read the input image (3d.jpg) using cv2.imread().
* Convert the input BGR image into a grayscale image using cv2.cvtColor().
* Apply Global Thresholding on the grayscale image with a fixed threshold value of 127 using cv2.threshold().
* Apply Adaptive Thresholding using the Gaussian method (cv2.ADAPTIVE_THRESH_GAUSSIAN_C) via cv2.adaptiveThreshold().
* Apply Otsu's Thresholding using cv2.THRESH_BINARY + cv2.THRESH_OTSU to automatically compute the optimal threshold value.
* Display the original image along with the Global, Adaptive, and Otsu thresholded outputs in a $2 \times 2$ grid using Matplotlib.Stop the program.

# Procedure:
* Open Jupyter Notebook and create a new Python 3 notebook.
* Import the required image processing and visualization libraries (cv2, numpy, and matplotlib.pyplot).
* Load the target image (3d.jpg) from the working directory using cv2.imread() and convert it to grayscale using cv2.cvtColor(..., cv2.COLOR_BGR2GRAY).
* Perform Global Thresholding by passing a constant threshold value (127) and maximum pixel intensity (255) to cv2.threshold() with cv2.THRESH_BINARY.
* Perform Adaptive Thresholding using cv2.adaptiveThreshold() with cv2.ADAPTIVE_THRESH_GAUSSIAN_C, block size 11, and constant C = 2 to handle varying illumination across the image.
* Perform Otsu's Binarization using cv2.threshold() with cv2.THRESH_BINARY + cv2.THRESH_OTSU to automatically determine the optimal threshold from the image histogram.
* Arrange and display the original RGB image and the three segmented binary outputs in a $2 \times 2$ subplot layout using matplotlib.pyplot.

# Program:

```

import cv2
import numpy as np
import matplotlib.pyplot as plt


image = cv2.imread('3d.jpg')
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)


_, global_thresholded = cv2.threshold(gray_image, 127, 255, cv2.THRESH_BINARY)


adaptive_thresholded = cv2.adaptiveThreshold(
    gray_image, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2
)


_, otsu_thresholded = cv2.threshold(
    gray_image, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU
)


plt.figure(figsize=(10, 8))


plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')


plt.subplot(2, 2, 2)
plt.imshow(global_thresholded, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')


plt.subplot(2, 2, 3)
plt.imshow(adaptive_thresholded, cmap='gray')
plt.title("Adaptive Thresholding")
plt.axis('off')


plt.subplot(2, 2, 4)
plt.imshow(otsu_thresholded, cmap='gray')
plt.title("Otsu's Method")
plt.axis('off')

plt.tight_layout()
plt.show()
```
# Output:
<img width="137" height="195" alt="image" src="https://github.com/user-attachments/assets/a347718a-d395-421b-9aeb-e78522c790ef" />




<img width="517" height="492" alt="image" src="https://github.com/user-attachments/assets/42525732-c164-43e1-aca2-f33a7ca7f237" />


# Result
Thus, image segmentation was successfully implemented using Global Thresholding, Adaptive Thresholding, and Otsu's Method in Python using OpenCV.
