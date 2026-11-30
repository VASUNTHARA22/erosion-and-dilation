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

## Developed By

**Name:** S VASUNTHARA SAI

**Register No:** 212224230297

```

import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Create a black image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Step 2: Add text to the image
font = cv2.FONT_HERSHEY_SIMPLEX

cv2.putText(
    image,
    'VASUNTHARA SAI ',
    (100, 250),
    font,
    1,
    (255, 255, 255),
    2,
    cv2.LINE_AA
)

# Step 3: Create a kernel
kernel = np.ones((3, 3), np.uint8)

# Step 4: Opening Operation (Erosion followed by Dilation)
opened_image = cv2.morphologyEx(
    image,
    cv2.MORPH_OPEN,
    kernel
)

# Step 5: Closing Operation (Dilation followed by Erosion)
closed_image = cv2.morphologyEx(
    image,
    cv2.MORPH_CLOSE,
    kernel
)

# Step 6: Display all images
plt.figure(figsize=(15, 5))

plt.subplot(1, 3, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 3, 2)
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))
plt.title("Opening Operation")
plt.axis("off")

plt.subplot(1, 3, 3)
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))
plt.title("Closing Operation")
plt.axis("off")

plt.tight_layout()
plt.show()

print("Morphological operations completed successfully!")

```

## Output

### Original Image

- A text image containing characters is displayed.
- The image serves as the input for morphological processing.
<img width="260" height="253" alt="image" src="https://github.com/user-attachments/assets/72703e30-c977-4026-961b-ae66e014f80e" />


### Erosion

- Original image is displayed.
- Eroded image is displayed.
- The thickness of the characters is reduced.
- Object boundaries shrink inward.
<img width="252" height="251" alt="image" src="https://github.com/user-attachments/assets/4f71f574-eb02-467d-9ac9-ee0808409521" />


### Dilation

- Original image is displayed.
- Dilated image is displayed.
- The thickness of the characters increases.
- Object boundaries expand outward.
<img width="255" height="253" alt="image" src="https://github.com/user-attachments/assets/cb8dee9d-e641-4034-abd5-dd802ddaee22" />


## Result

Thus, the morphological operations **Erosion** and **Dilation** are successfully implemented using OpenCV.
