# HydroVision

Camera-driven deep learning for automated irrigation. Built for course 67547, Engineering Project and Workshops, at the Hebrew University of Jerusalem.

HydroVision looks at a single RGB image of a potted plant and decides whether it **needs water** or **is OK**. A soil-moisture sensor was used to label the training data, but it is not needed to run the model.

The model produces a decision only. Driving a water pump with it is future work.

## Data

| Dataset | Contents | Link |
|---|---|---|
| In-distribution | 50 labelled videos (`.avi`) recorded with our rig | [Google Drive](https://drive.google.com/drive/folders/1sDlFLWCHNtWwao13UI4ELK_emcg1i4md) |
| Out-of-distribution | 115 plant images collected from the internet | [Google Drive](https://drive.google.com/drive/folders/1OOJoKSumNXePE9ZNKgnojdi9mih5jYhJ) |

The out-of-distribution images belong to their original owners.

### In-distribution videos

The videos were recorded with an Intel RealSense D435i (RGB stream only). An Arduino UNO with a capacitive soil-moisture sensor v1.2 supplied the moisture readings.

File names carry the label and the sensor reading:

```
[TEST<k>_]<Y|N>_vid_<YYYY-MM-DD>_<HH-MM-SS>_moisture_<raw>.avi
```

- `Y`: needs water. `N`: plant is OK.
- `<raw>`: raw sensor reading. Higher means drier soil.
- `TEST`: the video is reserved for the test set.

Videos are split before frames are extracted, so frames from one video never appear in two splits. Each video gives 100 frames.

| Split | Videos | Frames |
|---|---|---|
| Train | 38 | 3,800 |
| Validation | 2 (random seed 42) | 200 |
| Test | 10 (5 `Y`, 5 `N`) | 1,000 |

### Out-of-distribution images

Names starting with `y` are labelled needs water (57 images), and names starting with `n` are labelled OK (58 images). These labels were assigned by visual inspection, not by a sensor.

## Model

- **Backbone:** MobileNetV3-Small, pretrained on ImageNet, with all layers fine-tuned
- **Head:** Linear(576 → 128) → ReLU → Dropout(0.3) → Linear(128 → 1) → Sigmoid
- **Training:** binary cross-entropy, Adam (learning rate 1e-4), batch size 16, 10 epochs
- **Augmentation:** horizontal flip, rotation, colour jitter and random erasing
- **Decision:** needs water if the output is above 0.5

## Running it

`final_project_model.py` is exported from a Google Colab notebook. It mounts Google Drive, so it is meant to run in Colab.

1. Add the data to your Google Drive at these paths:

   | Data | Path |
   |---|---|
   | In-distribution videos | `My Drive/DataSet` |
   | Out-of-distribution images | `My Drive/project/samples` |

2. Open a Colab notebook with a GPU runtime and paste in the contents of `final_project_model.py`.
3. Run it. It extracts and splits the frames, trains the model, prints a prediction for each out-of-distribution image, and then prints accuracy on the test videos.

**Note:** each run deletes and recreates `My Drive/project/extracted_images`. The trained model is not saved to disk, and results can vary between runs because only the video split uses a fixed seed.

## Repository contents

| File | Purpose |
|---|---|
| `final_project_model.py` | Full pipeline: frame extraction, splitting, training, inference and evaluation |
| `README.md` | This file |
