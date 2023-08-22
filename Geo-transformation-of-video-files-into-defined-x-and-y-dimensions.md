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