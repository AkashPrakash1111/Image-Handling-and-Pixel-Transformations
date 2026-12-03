# Image Processing using OpenCV


# Program Developed By

**Name:** AKASH PRAKASH

**Register Number:** 212224240008


## AIM
Write a Python program using OpenCV to perform basic image processing operations including:

- Read and display an image.
- Draw basic shapes and text.
- Perform color space conversions.
- Access and modify pixel values.
- Resize and crop an image.
- Flip an image horizontally and vertically.

---

## Software Required
- Anaconda (Python 3.7 or above)
- Jupyter Notebook
- OpenCV (`cv2`)
- Matplotlib

---

## Algorithm

### Step 1
Import the required libraries (`cv2`, `matplotlib.pyplot`).

### Step 2
Read the image from the local directory and display it.

### Step 3
Draw graphical objects such as:
- Line
- Circle
- Rectangle
- Text

### Step 4
Convert the image into different color spaces:
- RGB
- HSV
- Grayscale
- YCrCb

### Step 5
Modify pixel values by changing a selected region.

### Step 6
Resize the image.

### Step 7
Crop a Region of Interest (ROI).

### Step 8
Flip the image horizontally and vertically.

---

# Ex. No. 01

## 1. Import the required libraries.

```python
import cv2
import matplotlib.pyplot as plt
```

---

## 2. Read the image.

```python
img = cv2.imread("Joel_John_Jobinse_Photo.jpg")
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
```

## 3. Display the image.

```python
plt.imshow(img)
plt.axis("off")
plt.show()
```



---

## 4. Draw a diagonal line.

```python
cv2.line(img, (0,0), (500,500), (255,0,0), 5)

plt.imshow(img)
plt.axis("off")
plt.show()
```


---

## 5. Draw a circle.

```python
cv2.circle(img, (350,250), 80, (0,255,0), 5)

plt.imshow(img)
plt.axis("off")
plt.show()
```



---

## 6. Draw a rectangle.

```python
cv2.rectangle(img, (80,100), (280,320), (255,255,0), 4)

plt.imshow(img)
plt.axis("off")
plt.show()
```


---

## 7. Add text to the image.

```python
cv2.putText(
    img,
    "Joel John Jobinse",
    (50,50),
    cv2.FONT_HERSHEY_SIMPLEX,
    1,
    (255,0,255),
    2
)

plt.imshow(img)
plt.axis("off")
plt.show()
```


---

## 8. Convert the image to HSV.

```python
hsv = cv2.cvtColor(img, cv2.COLOR_RGB2HSV)

plt.imshow(hsv)
plt.axis("off")
plt.show()
```

---

## 9. Convert the image to Grayscale.

```python
gray = cv2.cvtColor(img, cv2.COLOR_RGB2GRAY)

plt.imshow(gray, cmap="gray")
plt.axis("off")
plt.show()
```


---

## 10. Convert the image to YCrCb.

```python
ycrcb = cv2.cvtColor(img, cv2.COLOR_RGB2YCrCb)

plt.imshow(ycrcb)
plt.axis("off")
plt.show()
```

---

## 11. Convert HSV back to RGB.

```python
rgb = cv2.cvtColor(hsv, cv2.COLOR_HSV2RGB)

plt.imshow(rgb)
plt.axis("off")
plt.show()
```

---

## 12. Access and modify pixel values.

```python
modified = img.copy()

modified[100:180,100:180] = [255,255,255]

plt.imshow(modified)
plt.axis("off")
plt.show()
```

---

## 13. Resize the image.

```python
resized = cv2.resize(img, None, fx=0.5, fy=0.5)

plt.imshow(resized)
plt.axis("off")
plt.show()
```


---

## 14. Crop the image.

```python
crop = img[100:450,100:400]

plt.imshow(crop)
plt.axis("off")
plt.show()
```

---

## 15. Flip the image horizontally.

```python
horizontal = cv2.flip(img, 1)

plt.imshow(horizontal)
plt.axis("off")
plt.show()
```

---

## 16. Flip the image vertically.

```python
vertical = cv2.flip(img, 0)

plt.imshow(vertical)
plt.axis("off")
plt.show()
```

---

# Result

Thus, the image was successfully read, displayed, modified using various OpenCV drawing functions, converted into different color spaces, resized, cropped, and flipped successfully using Python and OpenCV.
