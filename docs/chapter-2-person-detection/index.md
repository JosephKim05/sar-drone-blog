# Chapter 2: Finding people in drone photos

## The problem

Drones can photograph a search area in minutes, but finding a tiny person in hundreds of photos is slow, so this tool flags the photos most likely to show someone, so the SAR team knows where to look first.

## Pipeline

| Step | Where | Link |
|---|---|---|
| Train VisDrone model | Colab | |
| Train HERIDAL model | Colab | [Notebook](https://github.com/JosephKim05/aerial-person-detection) |
| Run detection | My laptop | |

## Step 1: Plain YOLO (`detect.py`)

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")
results = model("images/test2.jpg", classes=[0], conf=0.15, imgsz=1280, iou=0.5)
print("People found:", len(results[0].boxes))
results[0].save("outputs/out.jpg")
```
- `print("People found:", len(results[0].boxes))`  Counts the number of boxes detected. The boxes each have a confidence score from 0 to 1 and each box marks a suspected person. YOLO returns a list of results, so `[0]` picks the first and only result. Since python counts from 0, the first item is 0. Some boxes may be on bushes or shadows, and some people may be missed.
- `results = model("images/test2.jpg", classes=[0], conf=0.15, imgsz=1280, iou=0.5)` if the model knows 80 kind of objects, class 0 represents person in COCO (dataset this model learned from) it is trying to find. Trade off: 0.15 is low, bringing more false alarms. SAR uses this as a missing person is worse than a false alarm. Boxes below 0.15 are dropped and don't get to have a box created around it. The model shrinks every photo to this size before looking at it. Bigger size images keeps more pixels, allowing a tiny hiker stay big enough for recognition. The program runs slower, however. If two boxes over lap more than 50%, the model keeps the one with the higher confidence and removes the other.
`from ultralytics import YOLO`
- It loads the YOLO tool from Ultralytics library.
`model = YOLO("yolov8n.pt")`
- n in yolov8n represents nano. The speed is fastest, but has the lowest accuracy. I started with the smallest model because I was running the tests on a laptop, not a GPU. There are bigger sizes for yolov8 that runs more accurate, but slower.
`results[0].save("outputs/out.jpg")`
- It saves one image, with the boxes and confidence scores drawn on it.

## Step 2: Slicing with SAHI (`detect_sahi.py`)
```python
from sahi import AutoDetectionModel
from sahi.predict import get_sliced_prediction

model = AutoDetectionModel.from_pretrained(
    model_type="ultralytics",
    model_path="visdrone_yolov8s.pt",
    confidence_threshold=0.2,
    device="cpu",
)

result = get_sliced_prediction(
    "images/test4.jpg",
    model,
    slice_height=640,
    slice_width=640,
    overlap_height_ratio=0.4,
    overlap_width_ratio=0.4,
)

result.object_prediction_list = [
    p for p in result.object_prediction_list if p.category.id in (0,1)
]

scores = sorted((p.score.value for p in result.object_prediction_list), reverse=True)
print(scores[:10])

print("People found:", len(result.object_prediction_list))
result.export_visuals(export_dir="outputs/", file_name="sahi_s_test4_192_020")
```


## Step 3: Training on top-down SAR photos (HERIDAL)

Ran in Google Colab on a free T4 GPU. [Notebook and README](https://github.com/JosephKim05/aerial-person-detection)

VisDrone is mostly street-level and urban. Real SAR photos are shot straight down over wilderness, so I fine-tuned on **HERIDAL**: 1,647 drone photos (4000×3000) taken from 40–65 m, with people labeled (Božić-Štulić et al., 2019).

- **Tiling:** people are only ~30–60 px wide, and shrinking a 4000 px photo to 640 px would erase them. So each photo is cut into 640 px tiles at full resolution, with 160 px of overlap. I kept 10% of the empty tiles so the model also learns "no person."
- **Split:** HERIDAL's own test photos were held out. 10% of the training photos became a validation set.
- **Training:** YOLOv8s, starting from COCO weights, for 40 epochs (early stopping, patience 10) at 640 px.

### Results on the held-out test set

| Precision | Recall | mAP50 | mAP50-95 |
|---|---|---|---|
| 0.919 | 0.863 | 0.926 | 0.606 |

Test set: 101 photos → 892 tiles, 564 labeled people. Scores are per tile, not per full photo. See [Limits](../limits.md).

## Code

- Person detector (HERIDAL): [aerial-person-detection](https://github.com/JosephKim05/aerial-person-detection)
- Search planner: [sar-search-planner](https://github.com/JosephKim05/sar-search-planner)
