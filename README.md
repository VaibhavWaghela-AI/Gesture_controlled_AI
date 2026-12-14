# Gestura: Gesture-Controlled Computer

Control your laptop with hand gestures: move the mouse, switch slides, play or pause videos and change the volume.

Gestura has two versions:

1. **IMU glove (ESP32 + MPU6050):** a wrist sensor streams motion data over serial, and a neural network classifies 6 motions.
2. **Camera glove (webcam + MediaPipe):** hand landmarks from the webcam feed a neural network that classifies 7 hand shapes.

## 1. IMU glove (`esp_app.py`)

An ESP32 reads a 6-axis MPU6050 (accelerometer + gyroscope) and sends the readings over USB serial at 115200 baud.

| Gesture | Slideshow | Browser | Media (YouTube) | System |
| --- | --- | --- | --- | --- |
| Flick right | Next slide | Next tab | +5 s | Alt+Tab |
| Flick left | Previous slide | Previous tab | −5 s | Show desktop |
| Twist clockwise | Start show | New tab | Volume up | Task view |
| Twist anticlockwise | End show | Close tab | Volume down | Close window |
| Shake | Black screen | Refresh | Play / pause | Lock |

- **Air mouse mode:** tilting the hand moves the cursor (with a dead zone to stop jitter), and a sharp, fast motion clicks. Press Esc to leave.
- **Model:** a Keras dense network (128 → 64 → 32 → 6) on the 6 sensor values, standardized with a saved scaler. Gestures fire above 75% confidence, with a 1-second cooldown.
- **Clean training data:** `ESP_train.py` drops samples labeled as a gesture but recorded with too little gyroscope energy, so slow "silence" doesn't teach the model the wrong thing.

## 2. Camera glove (`gestura.py`, `multimode_glove.py`)

MediaPipe finds 21 hand landmarks per frame, and a Keras network (`gesture_model_7class.h5`) classifies them:

| Gesture | Action |
| --- | --- |
| Index finger up | Move mouse |
| Pinch thumb + index | Left click |
| Peace sign | Switch mode / next slide |
| Open palm | Play / pause |
| Fist | Scroll / mute / show desktop |
| Thumbs up / down | Volume or next / previous |

Predictions are smoothed over the last 6 frames and need 88% confidence before an action fires.

## Files

| File | Purpose |
| --- | --- |
| `esp_data_collection.py` | Record labeled IMU gestures from the ESP32 to `imu_data.csv` |
| `ESP_train.py` | Clean the IMU data and train `imu_model.h5` |
| `esp_app.py` | IMU controller app (Tkinter) with modes and air mouse |
| `mouse_cal.py` | Live sensor dashboard for calibrating the air mouse |
| `data_collection.py` | Record MediaPipe hand landmarks to `gesture_data_final.csv` |
| `train_NN.py` | Train the 7-class camera model |
| `gestura.py`, `multimode_glove.py` | Camera-based controllers |
| `wrist.py` | Rule-based camera controller (no model) |
| `port.py` | List serial ports to find the ESP32 |

## Run it

```bash
pip install -r requirements.txt pyserial
```

- **IMU glove:** flash the ESP32 to print MPU6050 readings over serial, set `SERIAL_PORT` in `esp_app.py` (run `python port.py` to find it), then run `python esp_app.py`.
- **Camera glove:** `python gestura.py`. A plain dark glove against a light background gives the most stable tracking.

## Tech stack

Python · TensorFlow/Keras · scikit-learn · MediaPipe · OpenCV · PyAutoGUI · pyserial · ESP32 · MPU6050
