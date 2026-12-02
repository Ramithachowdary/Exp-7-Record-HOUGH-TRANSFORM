# EX-7 HOUGH TRANSFORM

## Name: RAMITHA CHOWDARY S

## Reg No: 212224240130

## Aim

To write a Python program to detect the lines using Hough Transform.

## Software Required

- Anaconda - Python 3.7
- OpenCV
- NumPy
- Matplotlib

## Algorithm

Step 1 Import all the necessary modules for the program.

Step 2 Load an image using the `cv2.imread()` function from the cv2 module.

Step 3 Convert the image into grayscale using `cv2.cvtColor()`.

Step 4 Using the Canny operator from cv2, detect the edges of the image.

Step 5 Using `cv2.HoughLinesP()`, detect the line coordinates for every point in the image.

Step 6 Using a for loop, draw the lines on the original image using the detected coordinates.

Step 7 Display the input image, grayscale image, Canny edges and the result of the Hough Transform using Matplotlib.

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 2: Load the image using imread() from cv2 module
image = cv2.imread('ramitha.png')  # Replace 'image.jpg' with your image path

# Step 3: Convert the image to grayscale
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Input image and grayscale image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('off')
plt.show()

plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')
plt.show()

# Step 4: Using Canny operator from cv2, detect the edges of the image
edges = cv2.Canny(gray_image, 50, 150)  # Canny edge detection with threshold values 50 and 150

# Canny Edge Detector output
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')
plt.show()

# Step 5: Using the HoughLinesP(), detect line coordinates for every point in the image
# The parameters of HoughLinesP are: image, resolution, threshold, minLineLength, maxLineGap
lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 50, minLineLength=50, maxLineGap=10)

# Step 6: Using a for loop, draw the lines on the original image using the detected coordinates
# The lines variable contains the endpoints of the detected lines
for line in lines.reshape(-1, 4):  # reshape works for every OpenCV version
    x1, y1, x2, y2 = line  # Unpacking the line coordinates
    cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 2)  # Draw green lines with thickness of 2

# Display the result of Hough Transform (Image with lines)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Image with lines drawn
plt.title("Result of Hough Transform")
plt.axis('off')
plt.show()
```

## Output

**Input image**

<img src="output/01.png" alt="Input image" width="400">

**Grayscale image**

<img src="output/02.png" alt="Grayscale image" width="400">

**Canny edge detector**

<img src="output/03.png" alt="Canny edge detector" width="400">

**Hough transform**

<img src="output/04.png" alt="Hough transform" width="400">

## Result

Thus, the Hough Transform experiment was performed using OpenCV and Python, and the lines were detected and displayed successfully.
