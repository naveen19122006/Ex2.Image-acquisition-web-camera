# Ex2.Image-acquisition-web-camera
Image acquisition using a webcam involves capturing real-time video frames using OpenCV in Python. The program displays live video, resizes the window, rotates frames, and saves selected frames as JPG files, demonstrating basic image capture and processing techniques.

## Aim 

To write a Python program using OpenCV to capture an image from the webcam and perform the following operations:

Write the frame as a JPG file
Display the video
Display the video by resizing the window
Rotate and display the video

## 🛠️ Software Used

Laptop with Jupyter lab


## ⚙️ Algorithm

### Step 1:
Import the required libraries and initialize the webcam using `cv2.VideoCapture()`.

### Step 2:
Capture frames continuously from the webcam.

### Step 3:
Save a frame as a JPG image using `cv2.imwrite()`.

### Step 4:
Display the live video stream using `cv2.imshow()`.

### Step 5:
Resize the frame and rotate it using OpenCV functions, then display the processed frames.

## 💻 Program

### Developed By:
**Name:** NAVEEN KUMAR E 

### Register No:
212224230181

#### i) Write the frame as JPG file
```python
import cv2
import matplotlib.pyplot as plt
from IPython.display import clear_output
import time

cap = cv2.VideoCapture(0)
ret, frame = cap.read()
if ret:
    cv2.imwrite("captured_frame.jpg", frame)
cap.release()

captured_image = cv2.imread('captured_frame.jpg')

plt.imshow(captured_image[:,:,::-1])
plt.title('Captured Frame')
plt.axis('off')
plt.show()
```

#### ii) Display the video

```python
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    frame_rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()
```

#### iii) Display the video by resizing the window

```python
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    resized_frame = cv2.resize(frame, (100, 150))  # Resize to 320x240
    frame_rgb = cv2.cvtColor(resized_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()

```

####  iv) Rotate and display the video

```python
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    rotated_frame = cv2.rotate(frame, cv2.ROTATE_90_CLOCKWISE)
    frame_rgb = cv2.cvtColor(rotated_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()
```


---

## Output

### i) Write the frame as JPG image
Captured image is saved as `captured_image.jpg`

<img width="537" height="422" alt="image" src="https://github.com/user-attachments/assets/07d53c32-470c-41b6-9d70-b95a3b736c41" />


### ii) Display the video
Live webcam video is displayed

<img width="508" height="381" alt="image" src="https://github.com/user-attachments/assets/d2b017ce-0a21-46d1-8974-6493b7c4e794" />

### iii) Display the video by resizing the window
Video is shown in resized resolution (640 × 480)

<img width="257" height="378" alt="image" src="https://github.com/user-attachments/assets/4f8278d7-593c-48bd-b841-aa318325d744" />

### iv) Rotate and display the video
Video is displayed after rotation (90° clockwise)

<img width="293" height="394" alt="image" src="https://github.com/user-attachments/assets/6c06678c-6cfa-4c42-930d-e6d110293e29" />

## Result

The Python program was successfully executed using OpenCV. The webcam was accessed, and live video streaming was displayed on the screen. The video output was resized and shown correctly in a separate window. Rotation transformations were applied to the frames, and the modified video was displayed in real time. A frame was captured and stored as a JPG image file upon user input. The program effectively demonstrated image acquisition and basic image processing operations using a web camera.
