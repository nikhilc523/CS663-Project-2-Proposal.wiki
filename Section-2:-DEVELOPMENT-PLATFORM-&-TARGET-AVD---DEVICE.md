Perfect — here’s **Section 2** rewritten in **strict `##` / `###` GitHub Wiki heading format** (no tables that break formatting, easy to paste directly and render cleanly).
This style is consistent with GitHub Wiki Markdown and renders clearly without special styling issues.

---

## Section 2: DEVELOPMENT PLATFORM & TARGET AVD / DEVICE

The proposed application will be developed and tested using **Android Studio** with **TensorFlow Lite** integration for on-device pose estimation and fall detection.

---

### Development Environment

* **IDE:** Android Studio Ladybug (2024.2.1)
* **Programming Languages:** Kotlin (Android), Python (for testing scripts)
* **AI Frameworks:** TensorFlow Lite 2.15, MediaPipe
* **Target API Level:** API 31 (Android 12)
* **Build System:** Gradle (KTS DSL)

---

### Libraries and Dependencies

* **CameraX:** Capture live frames for real-time pose estimation
* **ML Kit / TensorFlow Lite Task Library:** Run pose estimation and extract keypoints on-device
* **SmsManager:** Send emergency alerts via SMS
* **TextToSpeech:** Provide audio feedback for accessibility
* **Wear OS Data Layer API:** Synchronize IMU (accelerometer and gyroscope) data from smartwatch
* **OpenCV 4.8.0 (Optional):** Auxiliary computer vision preprocessing and visualization

---

### Target Devices and Configurations

* **Samsung Galaxy S22 (Android 13):** Primary device for real-time testing and performance benchmarking
* **Google Pixel 6 (Android 12):** Baseline test device for TensorFlow Lite inference speed
* **Fossil Gen 6 Smartwatch (Wear OS 3.5):** Used for optional IMU fusion experiments (accelerometer + gyroscope)

---

### Performance Goals

* **Inference Speed:** 25–60 FPS depending on model
* **Latency:** Under 150 ms from frame capture to inference result
* **Battery Impact:** Less than 10% drain per hour during continuous monitoring
* **Model Size:** Under 25 MB (compressed TensorFlow Lite model)

---

### Optional Tools

* **TensorBoard:** Visualize training and tuning results
* **Android Profiler:** Analyze CPU/GPU usage during inference
* **ADB & Logcat:** Capture runtime logs and system performance
* **GitHub Wiki / GitHub Actions:** Documentation and CI/CD for reproducibility

---

### Summary

This section defines the full software and hardware setup for implementing and testing the posture monitoring and fall detection system.
The development environment ensures efficient **on-device inference**, supports **real-time processing**, and integrates with **Wear OS** devices and emergency communication APIs.

---

Would you like me to format **Section 3: Algorithms** next in this same GitHub Wiki `##` / `###` heading style?
