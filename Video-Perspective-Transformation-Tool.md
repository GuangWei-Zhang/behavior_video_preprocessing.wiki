## Wiki Page: Video Perspective Transformation Tool

### Overview
The provided code is a Python program that utilizes the OpenCV library to perform perspective transformation on videos. The user is prompted to select points on the first frame of each video which then serves as the basis for the transformation throughout the entire video.

### Libraries and Dependencies
1. `cv2`: OpenCV library for computer vision tasks.
2. `numpy as np`: A library for numerical operations.
3. `tkinter`: GUI library used for file dialog prompts.
4. `timeit`: Utility for timing code execution.

### Main Functions

#### 1. `draw_circle(event, x, y, flags, param)`
This function allows the user to draw a circle on an image by double-clicking on it. This serves as a way to mark points for perspective transformation.

Parameters:
- `event`: Event from OpenCV.
- `x, y`: The (x,y) coordinates of the mouse position during the event.
- `flags, param`: Additional event parameters (not directly used in this function).

#### 2. File Selection via GUI
- A GUI dialog is displayed for the user to select multiple video files for processing.
  
#### 3. Set Transformation Points
For each selected video, the user double clicks points on the first frame to be used for the perspective transformation. These points are saved in `video_points` dictionary.

#### 4. Apply Perspective Transformation and Save to New File
The selected videos are processed frame by frame. Each frame undergoes a perspective transformation using the points specified by the user. The transformed video is saved to a new file with a modified filename.

### Key Variables

- `posList`: List that stores the (x,y) positions of the circles (points) drawn by the user on the image.
- `box_length, box_width`: Desired dimensions for the output video after transformation.
- `fourcc`: Codec used for video writing.
- `video_points`: Dictionary that maps video filenames to their respective selected transformation points.
  
### Execution Flow

1. The program starts by initializing necessary variables, including `posList`, `box_length`, `box_width`, and the video codec `fourcc`.
2. The user selects one or more video files using a GUI file dialog.
3. For each selected video:
    - The first frame of the video is displayed.
    - The user double-clicks to select transformation points.
    - The selected points are stored in `video_points`.
4. For each selected video:
    - The video is read frame by frame.
    - Each frame is transformed using the earlier selected points.
    - The transformed frames are written to a new video file.
5. The total execution time is displayed.

### Notes

- The user is expected to select 4 points (since `pts1` is set to use these 4 points for transformation).
- The video output format is `mp4` with the filename modified to include "_Social_preference_test_500x250p.mp4".
- The code doesn't include error handling for invalid selections or cases where fewer or more than 4 points are selected.

### Possible Enhancements

1. **Error Handling**: The code can be improved by adding error handling, such as checking for valid point selections.
2. **Customization**: The output dimensions and codec could be made customizable via command-line arguments or GUI inputs.
3. **Optimization**: The program's speed and efficiency can be improved by exploring ways to optimize the image transformation process.

```
import cv2
import numpy as np
from tkinter import Tk, filedialog
import timeit
import os

def draw_circle(event, x, y, flags, param):
    global posList, img_raw
    if event == cv2.EVENT_LBUTTONDBLCLK:
        cv2.circle(img_raw, (x, y), 5, (255, 0, 0), -1)
        posList.append((x, y))
        print(posList)

box_length = 500
box_width = 250
fourcc = cv2.VideoWriter_fourcc('m', 'p', '4', 'v')
start = timeit.default_timer()

# GUI File selection
root1 = Tk()
filez = filedialog.askopenfilenames(parent=root1, title='Choose file')
root1.destroy()

video_points = {}

for fullFileName in filez:
    posList = []
    cap = cv2.VideoCapture(fullFileName)
    ret, img_raw = cap.read()
    img_raw = cv2.UMat(img_raw)

    for _ in range(1):
        ret, img_raw = cap.read()
        if not ret:
            break
        cv2.namedWindow("image")
        cv2.setMouseCallback("image", draw_circle)
        while True:
            cv2.imshow('image', img_raw)
            k = cv2.waitKey(20) & 0xFF
            if k == ord("c"):
                break
    cap.release()
    cv2.destroyAllWindows()
    video_points[fullFileName] = posList

for fullFileName in filez:
    cap = cv2.VideoCapture(fullFileName)
    if not cap.isOpened():
        print(f"Can't load the file: {fullFileName}")
        continue

    total_frames = int(cap.get(cv2.CAP_PROP_FRAME_COUNT))
    current_frame = 0

    root, ext = os.path.splitext(fullFileName)
    out = cv2.VideoWriter(root + '_Social_preference_test_500x250p.mp4', fourcc, 25, (box_length, box_width))
    while True:
        ret, img_raw = cap.read()
        if not ret:
            break

        current_frame += 1
        print(f"Processing {fullFileName}: {current_frame}/{total_frames} frames", end='\r')

        img_raw = cv2.UMat(img_raw)
        rows, cols, ch = img_raw.get().shape
        pts1 = np.float32(video_points[fullFileName])
        pts2 = np.float32([[0, 0], [box_length, 0], [0, box_width], [box_length, box_width]])
        M = cv2.getPerspectiveTransform(pts1, pts2)
        dst = cv2.warpPerspective(img_raw, M, (box_length, box_width))

        out.write(dst.get())

        if cv2.waitKey(1) & 0xFF == ord('q'):
            break

    print(f"Finished processing {fullFileName}")  # New line to clearly separate between files
    cap.release()
    out.release()
    cv2.destroyAllWindows()

stop = timeit.default_timer()
print('Time: ', stop - start)

```