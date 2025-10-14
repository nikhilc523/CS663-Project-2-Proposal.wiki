# ⚙️ Section 2 – Development Platform and Target AVD / Device

## 🧩 Software Environment

| Component | Specification / Version | Purpose |
|------------|--------------------------|----------|
| **IDE** | Android Studio Ladybug (2024.2.1) | Primary Android development environment |
| **Programming Language** | Kotlin 1.9.0 (main app) + Python 3.11 (model training / testing) | Kotlin for GUI and TensorFlow Lite integration; Python for data pre-processing and re-training |
| **Gradle Plugin** | 8.5 (Android Gradle Plugin) | Project build system |
| **Target Android API Level** | API 31 – Android 12 (Snow Cone) | Balances modern permissions with Wear OS support |
| **Min SDK Level** | API 26 – Android 8 (Oreo) | Allows support for older phones used by seniors |
| **TensorFlow Lite Runtime** | v2.15 with NNAPI and GPU delegates | Executes pose estimation CNN/LSTM models on-device asynchronously |
| **MediaPipe Tasks Library** | v0.10+ | Optional pose landmark detection and rendering |
| **OpenCV** | 4.8.0 (Java bindings) | Image utilities (e.g., frame conversion YUV→RGB, visualization) |
| **Build Tools** | Android SDK Build-Tools 34.0.0 | APK compilation and signing |

---

## 🧠 Deep-Learning Framework Integration

| Element | Implementation |
|----------|----------------|
| **Framework** | TensorFlow Lite 2.15 (Kotlin API) |
| **Inference Type** | Asynchronous background thread (ExecutorService) to avoid UI blocking |
| **Model Formats** | `.tflite` MoveNet Lightning, BlazePose Full, and RTMPose converted from PyTorch |
| **Hardware Acceleration** | Uses NNAPI and GPU delegates for phones with Adreno / Mali GPUs |
| **Model Training / Fine-Tuning** | Conducted in Python using TensorFlow and Keras; custom fall dataset of ~2,000 frames *(Extra Credit A + D)* |
| **Sequence Model** | Optional LSTM layer added for temporal reasoning *(Extra Credit A)* |

---

## 📱 Target Devices and Testing

| Device | OS Version | Processor / RAM | Notes |
|---------|-------------|------------------|-------|
| **Google Pixel 6** | Android 12 | Tensor SoC / 8 GB | Primary benchmark device for FPS and latency |
| **Samsung Galaxy S22** | Android 13 | Snapdragon 8 Gen 1 / 8 GB | Secondary test device for GPU delegate behavior |
| **Fossil Gen 6 Wear OS Watch** | Wear OS 4 | Snapdragon Wear 4100+ | Streams IMU (accel + gyro) data for fusion testing *(Extra Credit C)* |
| **Android Emulator (Pixel 5)** | API 31 x86_64 – 1080×2400 portrait | — | Used for functional testing and GUI layout validation |

---

## 🌐 Supporting APIs and Services

| API / Service | Use Case |
|----------------|-----------|
| **CameraX ImageAnalysis** | Captures RGB frames at ~30 FPS for pose inference |
| **SmsManager / Intent** | Sends SMS alerts with GPS coordinates to contacts |
| **Fused Location Provider API** | Acquires current location with <10 m accuracy |
| **TextToSpeech API** | Converts alerts to audio for low-vision accessibility |
| **Vibrator API** | Haptic feedback for posture/fall events |
| **Wear OS Data Layer API** | Streams sensor data between watch and phone |
| **ARCore Depth / MiDaS (optional)** | Depth estimation for fall-plane confirmation *(Extra Credit C)* |
| **Gemini AI Toolkit (optional)** | Used for auto-generating UI mockups *(Extra Credit E)* |

---

## 🔄 Testing Strategy

- **Emulator Stage:** Verify GUI flow and TensorFlow Lite inference asynchronous threads operate without crash.  
- **Device Stage:** Measure latency and FPS on Pixel 6 and S22 using MoveNet Lightning.  
- **Sensor Stage:** Pair Wear OS watch → log IMU packets and synchronize with vision timestamps.  
- **Stress Test:** Run continuous monitoring for 1 hour → confirm battery drain ≤ 10%.  
- **Accessibility Check:** Validate TTS voice output and vibration feedback for low-vision users.  

---

## 🧪 Performance Targets

| Metric | Target | Notes |
|---------|---------|--------|
| **Inference Speed** | ≥ 25 FPS on MoveNet Lightning (model size < 5 MB) | Real-time performance |
| **CPU/GPU Utilization** | ≤ 70% combined | To avoid thermal throttling |
| **Battery Consumption** | ≤ 10% per hour continuous use | Long-term safety monitoring |
| **Latency** | < 100 ms per frame | From camera capture → pose → fall logic |
| **Location Fix Time** | < 3 s | For emergency SMS workflow |

---

## 🧰 Build Configuration Snippet

```gradle
android {
    compileSdk 31
    defaultConfig {
        applicationId "com.example.falldetection"
        minSdk 26
        targetSdk 31
        versionCode 1
        versionName "1.0"
    }
    buildFeatures {
        viewBinding true
    }
}

dependencies {
    implementation 'org.tensorflow:tensorflow-lite:2.15.0'
    implementation 'org.tensorflow:tensorflow-lite-gpu:2.15.0'
    implementation 'androidx.camera:camera-camera2:1.3.3'
    implementation 'androidx.camera:camera-lifecycle:1.3.3'
    implementation 'androidx.camera:camera-view:1.3.3'
    implementation 'com.google.android.gms:play-services-location:21.2.0'
}
```

---
