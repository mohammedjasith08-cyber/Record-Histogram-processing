# Record-Histogram processing

## Name : MOHAMMED JASITH J
## Reg No : 212225230180



---

## Aim

To write a Python program using OpenCV to perform histogram equalization on both grayscale and color images to enhance image contrast and brightness.

The program performs the following operations:

- Read and display a grayscale image  
- Plot histogram of the grayscale image  
- Apply histogram equalization on grayscale image  
- Read and display a color image  
- Plot histogram of B, G, R channels  
- Convert image to HSV color space  
- Apply histogram equalization on the Value (V) channel  
- Convert the enhanced image back to BGR format  
- Display original and enhanced images with histograms  

---

## Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (`cv2`)  
- NumPy  
- Matplotlib  

---

## Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the image `ashfak.jpg` in grayscale format.

### Step 3:
Display the grayscale image and plot its histogram.

### Step 4:
Apply histogram equalization using `cv2.equalizeHist()` to enhance contrast.

### Step 5:
Display original grayscale image, its histogram, enhanced image, and its histogram using a 2 × 2 grid.

### Step 6:
Read the same image in color format.

### Step 7:
Split the image into B, G, R channels and plot their histograms.

### Step 8:
Convert the image from BGR to HSV color space.

### Step 9:
Apply histogram equalization on the V (Value) channel.

### Step 10:
Merge the channels and convert the image back to BGR format.

### Step 11:
Display original color image, histogram, enhanced image, and enhanced histogram using a 2 × 2 grid.

---

## Program

### Developed By:
**Name:** MOHAMMED JASITH J

### Register No:
212225230180

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

```python

img = cv2.imread('jasith.jpeg.jpeg', cv2.IMREAD_GRAYSCALE)
```


```python
plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.show()
```

```python

plt.hist(img.ravel(),256,range = [0, 256]);
plt.title('Original Image')
plt.show()
```

```python
img_eq = cv2.equalizeHist(img)
```

```python
plt.hist(img_eq.ravel(), 256, range = [0, 256])
plt.title('Equalized Histogram')
```

```python

plt.imshow(img_eq, cmap='gray')
plt.title('Original Image')
plt.show()
```

```python

img = cv2.imread('jasith.jpeg.jpeg', cv2.IMREAD_COLOR)
img_hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
img_hsv[:,:,2] = cv2.equalizeHist(img_hsv[:, :, 2])
img_eq = cv2.cvtColor(img_hsv, cv2.COLOR_HSV2BGR)
plt.imshow(img_eq[:,:,::-1]); plt.title('Equalized Image');plt.show()
```
```python

plt.hist(img_eq.ravel(),256,range = [0, 256]); plt.title('Histogram Equalized');plt.show()
```

```python
plt.figure(figsize = (20,10))
plt.subplot(221); plt.imshow(img[:, :, ::-1]); plt.title('Original Color Image')
plt.subplot(222); plt.imshow(img_eq[:, :, ::-1]); plt.title('Equalized Image')
plt.show()
```

```python
plt.figure(figsize = [15,4])
plt.subplot(121); plt.hist(img.ravel(),256,range = [0, 256]); plt.title('Original Image')
plt.subplot(122); plt.hist(img_eq.ravel(),256,range = [0, 256]); plt.title('Histogram Equalized')
```









---

##  Output

### Grayscale Histogram Equalization

- Original grayscale image is displayed

<img width="482" height="545" alt="image" src="https://github.com/user-attachments/assets/62ceebed-4685-48b7-a655-a25dbb4c699d" />



- Histogram of original grayscale image is plotted

<img width="718" height="546" alt="image" src="https://github.com/user-attachments/assets/c83b4d08-7ab5-4496-b394-e185270b3a0d" />



- Enhanced image after histogram equalization is displayed

<img width="717" height="543" alt="image" src="https://github.com/user-attachments/assets/03e8ca22-cb78-4d71-86fe-20b501760f88" />




- Histogram of enhanced grayscale image shows improved contrast


<img width="455" height="550" alt="image" src="https://github.com/user-attachments/assets/7fa0961a-6fc8-4cd5-b7a1-a139ad222081" />


### Color Image Histogram Equalization

- Original color image is displayed

<img width="447" height="543" alt="image" src="https://github.com/user-attachments/assets/c2f4bac2-f2d2-4206-87f5-e617c42f349b" />


- Histogram of B, G, R channels is plotted

<img width="717" height="538" alt="image" src="https://github.com/user-attachments/assets/1ab73d8f-717b-45cd-9742-a01d570b4ec8" />

- Enhanced image after HSV-based equalization is displayed

<img width="1377" height="491" alt="image" src="https://github.com/user-attachments/assets/41be4cae-9de8-4f32-a0cd-923bf52d25a2" />





- Histogram of enhanced image shows better intensity distribution

<img width="1372" height="410" alt="image" src="https://github.com/user-attachments/assets/cc86af6d-c516-42af-b9c2-ebb51349a22c" />



---

## Result

Thus, histogram equalization is successfully performed on both grayscale and color images using OpenCV. The contrast and brightness of the images are significantly improved, enhancing visual quality and feature visibility.
