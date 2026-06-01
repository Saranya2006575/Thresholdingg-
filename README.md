# THRESHOLDING
## Aim
To segment the image using global thresholding, adaptive thresholding and Otsu's thresholding using python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV

## Algorithm
# Step1:
Load the necessary packages

# Step2:
Read the Image and convert to grayscale

# Step3:
Use Global thresholding to segment the image.

# Step4:
Use Adaptive thresholding to segment the image.

# Step5:
Use Otsu's method to segment the image and display the results.
## Program
### Saranya.J
### 212224240146

```python
# Load the necessary packages
import cv2
import numpy as np
import matplotlib.pyplot as plt




# Read the Image and convert to grayscale

# Step 2: Read the image and convert to grayscale
image = cv2.imread('kishore.tif')  # Replace with your image file path
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)  # Convert to grayscale


# Use Global thresholding to segment the image
# Original Image
plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert from BGR to RGB for display
plt.title("Original Image")
plt.axis('off')



# Use Adaptive thresholding to segment the image


# Step 3: Use Global Thresholding to segment the image
# Apply global thresholding with a threshold value of 127
# Step 4: Use Adaptive Thresholding to segment the image
# Apply adaptive thresholding using Gaussian method
adaptive_thresholded = cv2.adaptiveThreshold(gray_image, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2)
global_thresholded = cv2.threshold(gray_image, 127, 255, cv2.THRESH_BINARY)

# Use Otsu's method to segment the image 

# Step 3: Use Global Thresholding to segment the image
# Apply global thresholding with a threshold value of 127
_, global_thresholded = cv2.threshold(gray_image, 127, 255, cv2.THRESH_BINARY)


# Display the results





```
## Output

### Original Image
<img width="345" height="248" alt="image" src="https://github.com/user-attachments/assets/0a526a85-ffa3-4539-99da-a65fe7c7327e" />


### Global Thresholding
<img width="406" height="258" alt="image" src="https://github.com/user-attachments/assets/715dece5-d13f-464c-bca4-b50f3d5d4395" />



### Adaptive Thresholding
<img width="314" height="270" alt="image" src="https://github.com/user-attachments/assets/061ff3fa-976e-48b3-b16e-e3eb7eb701bd" />



### Optimum Global Thesholding using Otsu's Method
<img width="346" height="266" alt="image" src="https://github.com/user-attachments/assets/93e7f886-0855-41c3-8cd6-81ce1e40f2da" />



## Result
Thus the images are segmented using global thresholding, adaptive thresholding and optimum global thresholding using python and OpenCV.
