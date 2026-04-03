# Face Detection & Visualization Notebook

A simple Jupyter Notebook that allows you to upload an image containing human faces and displays it using Matplotlib.

## Overview

This notebook provides an easy-to-use interface to:
- Upload an image file (JPG, PNG, AVIF, etc.)
- Automatically display the uploaded image in the notebook
- Basic image loading and visualization using Matplotlib

## Features

- Interactive file uploader widget (Google Colab style)
- Supports common image formats
- Displays the image with proper figure size (800x600)
- Simple and clean visualization

## Requirements

- Python 3
- Jupyter Notebook / Google Colab
- Required Python packages:
  ```bash
  matplotlib
  ipywidgets
How to Use

Open the notebook in Jupyter Notebook or Google Colab.
Run the first code cell.
Click on the "Choose Files" button that appears.
Select an image that contains at least one human face.
The notebook will automatically display the uploaded image.

Example filename shown in the notebook: face.avif
Notebook Structure

One active code cell containing the image upload and display logic.
Uses Colab's built-in file upload widget for easy interaction.
Displays the image using matplotlib.pyplot.

Future Improvements (Optional)
You can extend this notebook to:

Perform actual face detection using libraries like:
OpenCV (cv2)
MTCNN
face_recognition
MediaPipe

Draw bounding boxes around detected faces
Add face landmark visualization
Support batch image processing
