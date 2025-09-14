# Object-Detection-Project-using-Edge-Impulse
This repository contains documentation for an object detection project focused on identifying common household objects like tomatoes, potatoes, and onions in real-time. The project leverages the power of Edge Impulse and a YOLO model for efficient, on-device machine learning.
Table of Contents
Project Overview

Real-World Applications

Working Principle

Technologies Used

Step-by-Step Guide

Contributing

Project Overview
This project is a practical demonstration of building a real-time object detection system. By following the detailed steps, you can collect your own image data, train a machine learning model, and deploy it to a device like a smartphone or an ESP32-CAM. The goal is to provide a clear pipeline for anyone to get started with on-device object detection without requiring extensive coding knowledge.

Real-World Applications
Object detection has a wide range of real-world uses. This project's methodology can be applied to create solutions for:

Smart Homes: Control appliances by detecting specific objects or gestures.

Retail & Inventory: Automate stock management by detecting and counting products on shelves.

Security & Surveillance: Identify people, vehicles, or suspicious items in restricted areas.

Environmental Monitoring: Recognize plants, animals, or waste for ecological research.

Traffic Management: Detect vehicles and pedestrians for smart city solutions.

Education & Learning: Develop interactive tools for real-time object recognition in educational settings.

Working Principle
The project follows a standard machine learning workflow tailored for edge devices:

Data Collection: Images or live video are captured using a camera (e.g., phone camera) and uploaded to Edge Impulse.

Data Labeling: Objects in the images are manually labeled with bounding boxes to create a training dataset.

Model Training: A YOLO model is trained on the prepared dataset to recognize and locate the defined objects.

Model Deployment: The optimized model is deployed to the target device (e.g., smartphone, ESP32-CAM).

Real-Time Detection: The deployed model processes the camera feed and identifies objects, drawing bounding boxes around them in real-time.

Technologies Used
Edge Impulse: A development platform for machine learning on edge devices.

YOLO (You Only Look Once): A popular and highly efficient object detection algorithm.

ESP32-CAM: A low-cost, WiFi-enabled camera board, often used for IoT and machine learning projects.

Step-by-Step Guide
This guide details the process of building the object detection project using the Edge Impulse platform.

Step 1: Open the Edge Impulse platform
Open the Edge Impulse platform and, in the dashboard, scroll down to the Labelling method and select one label per data.

Click on the "Data Acquisition" icon in the left-hand menu.

Step 2: Connect Your Device
To capture images with your phone's camera, click on "Connect a device".

Use your phone to scan the QR code to establish a connection between your phone and the Edge Impulse project.

Step 3: Capture and Label Images
Once connected, your phone will appear in the device list.

Use the phone's camera to capture images of the objects you want to detect.

Capture a minimum of 50 images for each object from various angles to ensure a robust dataset.

For each image, adjust the bounding box and assign a label to the object (e.g., Tomato, Potato, Onion).

Step 4: Create the Impulse
After labeling, click on "Create Impulse" in the left menu.

Set the Image width and image height to 96 pixels.

Add a Processing Block and a Learning Block.

For the Learning Block, select "Transfer Learning".

In the Images section of the menu, change the color setting from RGB to Gray Scale and save it.

Navigate to the "Feature generation" screen and click "Generate Features".

Step 5: Train the Model
Go to the "Transfer Learning" section.

Under "choose another model", select the "MobileNetV12" model.

Set the training cycles to 20.

Start the training process and analyze the training output to see your model's performance and accuracy.

Step 6: Deploy and Test
Go to "Model Testing" to evaluate your model.

Click "Classify all" to run a test on your dataset.

For deployment, go to the "Deployment" section and scan the QR code with your phone.

This will deploy the trained model directly to your phone, allowing you to use your camera to see your model detecting the objects in real-time.

Contributing
This project is a great starting point for anyone interested in object detection. Feel free to open issues to report bugs, suggest new features, or submit pull requests with improvements.
