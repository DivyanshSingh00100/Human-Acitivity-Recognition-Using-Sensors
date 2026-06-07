# Sensor-Based Human Activity Recognition Android Application

## Overview

This repository contains the source code for an Android application designed for sensor-based human activity recognition.

The model was developed using the Keras deep learning framework and trained on a sensor activity dataset containing seven daily activities:

* Biking
* Downstairs
* Jogging
* Sitting
* Standing
* Upstairs
* Walking

An LSTM-based model is used for activity classification and achieved an accuracy of 98% on the validation dataset.

The trained model is exported in protobuf format and integrated into the Android application for on-device inference. A Jupyter Notebook is included to demonstrate the model development and export process.

## Dependencies

* Python 3.6
* TensorFlow 1.13.1
* Keras

## Setup

1. Install Android Studio.
2. Import the Android application project.
3. The trained model is included in the assets directory.
4. Project dependencies are specified in the Gradle configuration and can be installed during setup.
