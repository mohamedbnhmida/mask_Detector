<p align="center"><img src="docs/banner.png" alt="Mask Detector" width="100%"></p>

# Mask Detector

Flutter app that detects in real time whether a person is wearing a face mask. Frames from the camera stream are run
through a TensorFlow Lite image classification model on the device; nothing is sent to a server.

## How it works

1. The app loads `assets/model.tflite` and `assets/labels.txt` at start-up.
2. It opens the camera and starts an image stream.
3. Each frame is classified and the label is shown live: **You are wearing a mask** or **You don't wear a mask**.

## Tech stack

Flutter · `camera` · `tflite` (TensorFlow Lite).

## Run

```sh
flutter pub get
flutter run   # on a physical Android or iOS device with a camera
```

The app uses the front camera (`cameras[1]`); change the index in `lib/main.dart` to use another one.
