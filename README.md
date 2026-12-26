# HydroVision

**Camera-Driven Deep Learning for Automated Irrigation**

HydroVision decides whether a potted plant needs water by looking at it. Fixed timers ignore the plant, and soil-moisture probes only measure one point in the pot. HydroVision instead uses a single RGB image and a lightweight neural network to classify the plant as **needs water** or **plant is OK**.

The project was built for course 67547, Engineering Project and Workshops, at the Hebrew University of Jerusalem.

## How it works

1. **Data collection:** an Intel RealSense D435i camera recorded short videos of potted plants, mainly spice herbs, while an Arduino UNO with a capacitive soil-moisture sensor measured the soil. The sensor readings were used to label the videos.
2. **Preprocessing:** 100 frames are taken from each video. Whole videos are assigned to training, validation or testing, so frames from one video never appear in more than one set.
3. **Training:** a MobileNetV3-Small network pretrained on ImageNet is fine-tuned with data augmentation.
4. **Decision:** the model takes one image and outputs the probability that the plant needs water.

The soil sensor is only needed to collect training data, not to use the model. Connecting the decision to a water pump is planned as future work.

## Data

The [in-distribution dataset](https://drive.google.com/drive/folders/1sDlFLWCHNtWwao13UI4ELK_emcg1i4md) contains the labelled plant videos we recorded, and the [out-of-distribution dataset](https://drive.google.com/drive/folders/1OOJoKSumNXePE9ZNKgnojdi9mih5jYhJ) contains plant images from the internet, used to test the model on unfamiliar plants and settings.

## Usage

The code is in `final_project_model.py`, exported from a Google Colab notebook.

1. Place the videos in `My Drive/DataSet` and the external images in `My Drive/project/samples`.
2. Paste the code into a Colab notebook with a GPU runtime and run it.

It extracts the frames, trains the model, classifies the external images and prints the test results.

## Built with

Python, PyTorch, torchvision, OpenCV, Pillow and Google Colab.
