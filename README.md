
# Vehicle Speed Detection & Tracking (YOLOv5)

A real-time, single-camera vehicle speed detection and tracking system built with **YOLOv5**, a custom **centroid/Kalman-based tracker**, and **pixel-to-real-world calibration** for accurate speed estimation. This project is suitable for traffic monitoring, law enforcement, and research applications.

---

## ✨ Features

* **Vehicle Detection** – Robust detection using YOLOv5.
* **Tracking** – Lightweight tracker (centroid/Kalman) for maintaining vehicle IDs and trajectories.
* **Speed Estimation** – Accurate speed computation with camera calibration.
* **Violation Alerts** – Visual highlighting of vehicles exceeding speed limits.
* **Real-Time Processing** – Works with both live webcam streams and recorded video.
* **Minimal Dependencies** – Pure Python implementation for easy deployment.

---

## 🚀 Usage

1. **Install Dependencies**

   ```bash
   pip install -r requirements.txt
   ```

   *(Alternatively, install manually: `pip install torch opencv-python yolov5`)*

2. **Set Video Path**
   Update `config.py` with the path to your video file (or `0` for webcam).

3. **Calibrate for Accuracy**
   Adjust the `pixels_to_meters` ratio in `main.py` based on a known distance in your video.

4. **Run the Project**

   ```bash
   python main.py
   ```

5. **View Results**
   A video window will display detected vehicles, assigned IDs, computed speeds, and violators highlighted in **red**.

---

## 📂 Project Structure

```
vehicle_speed_detection/
│
├── main.py             # Main orchestration script
├── detector.py         # YOLOv5 vehicle detection
├── tracker.py          # Custom tracker (centroid/Kalman)
├── speed_estimator.py  # Speed computation logic
├── helpers.py          # Utility & I/O functions
├── config.py           # Configuration (paths, thresholds)
├── outputs/            # Processed videos & logs
└── requirements.txt    # Dependencies
```

---

## ⚙️ Customization

* **Detection Model** – Replace or fine-tune with another YOLOv5 variant.
* **Tracking Logic** – Extend or switch to SORT/DeepSORT for advanced tracking.
* **Calibration** – Improve accuracy by calibrating with known real-world distances.
* **Logging** – Save results to CSV, database, or cloud for further analytics.

---

## 📌 Limitations

* Optimized for **fixed, single-camera setups**.
* Speed accuracy depends on **camera calibration**.
* Performance may degrade in **low-light or harsh weather conditions**.

---

## 🔮 Future Improvements

* Multi-camera support
* Integration with advanced tracking algorithms (SORT/DeepSORT)
* Edge/IoT deployment (Raspberry Pi, Jetson, etc.)

---

## 📚 References

* [YOLOv5](https://github.com/ultralytics/yolov5)
* [OpenCV](https://opencv.org/)
* Standard Kalman Filter–based tracking approaches
