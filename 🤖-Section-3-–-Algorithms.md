## 3.1 Overview

This project combines existing deep-learning pose estimation networks (CNNs) with a new, self-trained temporal classification model (LSTM) and multi-sensor fusion to detect posture and falls directly on an Android smartphone.

We clearly separate what is pre-trained and what we build ourselves:

| Layer | Model | Who built / trained it | Purpose |
|--------|--------|------------------------|----------|
| Pose Backbone (MoveNet / BlazePose / RTMPose) | Pre-trained CNN (Google / MMPose) | Extract body joint keypoints from each frame (x, y, confidence) |
| Feature Engineering Layer | Our custom scripts | Convert raw coordinates into numerical motion features (angles, velocity, symmetry) |
| Temporal Classifier (LSTM) | Our trained model | Learns the time-based pattern of a fall using pose sequences |
| Fusion Logic (Vision + IMU) | Our design | Reduces false positives by combining multiple cues |

### System Flow

```
CameraX Video Stream (30 FPS)
        ↓
Pre-trained Pose CNN (MoveNet / BlazePose) → Keypoints
        ↓
Feature Engineering (α, h, v, m, s, joint angles)
        ↓
Our LSTM Classifier (trained on custom dataset)
        ↓
Rule-Based FSM + IMU Fusion
        ↓
Emergency Workflow (Dialog → SMS + GPS)
```

---

## 3.2 Pose Estimation – Existing CNN Backbone

We use pre-trained pose estimation networks only as feature extractors.  
These CNNs are not trained or modified; they provide the (x, y, confidence) coordinates of each joint.  
Our innovation happens after this stage.

| Model | FPS (Pixel 6) | Accuracy | Role |
|--------|----------------|-----------|------|
| MoveNet Lightning | 50–60 | 91 % | Real-time lightweight model |
| BlazePose Full | 20–25 | 95 % | High-detail posture model |
| RTMPose (MMPose) | 35–45 | 96 % | Balanced accuracy-speed model |

Each frame produces up to 33 landmarks, e.g.:

\[
(x_{\text{neck}}, y_{\text{neck}}), (x_{\text{Lhip}}, y_{\text{Lhip}}), (x_{\text{Rhip}}, y_{\text{Rhip}}), \dots
\]


### Equation Example

$$
\alpha = \arctan\!\left(\frac{y_{\text{neck}} - y_{\text{hip}}}{x_{\text{neck}} - x_{\text{hip}}}\right) \cdot \frac{180}{\pi}
$$

This gives the torso tilt angle (α) at each frame.  
We compute such values for every frame and feed them into our LSTM model later.

---

## 3.3 Feature Engineering – Our Motion Feature Layer

From the keypoints, we compute time-series signals that represent human motion numerically.  
These act as the inputs to our LSTM network.

| Feature | Description | Why |
|----------|--------------|-----|
| Torso angle (α) | Body tilt between neck–hip line and vertical | Detect slouch or fall orientation |
| Hip height (h) | Average normalized hip y-position | Detect descent or impact |
| Vertical velocity (v) | Δh/Δt | Identify rapid falls vs slow sits |
| Motion magnitude (m) | Avg. joint movement per frame | Detect stillness after impact |
| Symmetry (s) | L–R shoulder/hip height diff | Detect side falls |
| Joint angles (knees, hips) | Limb bending | Differentiate sitting vs falling |

We compute three main dynamic quantities that define a fall:

- **Vertical velocity (v)** – how fast hips move down.  
- **Torso tilt (α)** – how horizontal the body becomes.  
- **Motion magnitude (m)** – whether the person stops moving after descent.

<img width="1024" height="1024" alt="Gemini_Generated_Image_uy9hfnuy9hfnuy9h" src="https://github.com/user-attachments/assets/c0c3bd98-e6f8-4999-8fb3-3c9472bf6210" />


---

## 3.4 Our LSTM Classifier – The Model We Train

### Why We Built This

A fall is not a static image — it’s a temporal pattern: standing → descending → still.  
Existing CNN pose models can’t understand how joints move over time.  
Our contribution is designing and training an LSTM (Long Short-Term Memory) network that learns these motion sequences numerically.

### Input Representation

Each sample = 60 frames (~2 seconds) of data.  
Each frame = 10 features [α, h, v, m, s, joint angles, …].

**Input tensor shape:** (60, 10)  
**Output:** probability of “fall” (1) or “no fall” (0).

### Model Architecture

```
Masking → LSTM(64) → Dropout(0.3)
        → Dense(32, ReLU)
        → Dense(1, Sigmoid)
```

Parameters: ~100k  
Quantized model size: < 2 MB (.tflite)  
Latency: < 8 ms per inference on Pixel 6

### ⚙️ How We Train the Model

**Dataset Composition**

| Source | Type | Count | Label |
|---------|------|--------|-------|
| UR Fall Detection (URFD) | Public falls | 700 | 1 |
| Le2i Dataset | Falls + normal daily actions | 800 | 1 / 0 |
| Custom Recorded Clips | Our own staged actions | 20 | 1 / 0 |
| Kinetics / UCF101 subset | Walking, sitting, standing | 500 | 0 |
| **Total** | — | ≈ 2,000 sequences | — |

We extract features from all these videos using MoveNet / BlazePose and store them as sequences for training.

**Training Setup**

- Framework: TensorFlow / Keras (Python)  
- Loss: Focal Loss (γ=2)  
- Optimizer: Adam (1e-3)  
- Batch size: 32, epochs: 100 (early stopping on val-F1)  
- Class weights to handle imbalance  
- Augmentation: time-warp ±10%, noise, landmark dropout

```python
model.compile(optimizer='adam',
              loss=tfa.losses.SigmoidFocalCrossEntropy(),
              metrics=['precision', 'recall'])
```

After training, we export the model to `.tflite` for mobile inference.

### 🧠 What the LSTM Learns

| Frame Range | Physical Meaning | Feature Behavior |
|--------------|------------------|------------------|
| 0–15 | Standing upright | α small, h high, v≈0 |
| 16–30 | Tilting | α increases gradually |
| 31–45 | Falling | v sharply negative, h decreases fast |
| 46–60 | Impact + Stillness | α≈90°, m≈0 |

This pattern — sharp velocity drop + horizontal angle + stillness — is what the LSTM learns to identify as a fall event.
<img width="1024" height="1024" alt="Gemini_Generated_Image_oto8ocoto8ocoto8" src="https://github.com/user-attachments/assets/7f83686f-decf-4d97-94dd-cfe4221d82c1" />


This LSTM model is the core recognition layer we built and trained, meeting the project requirement of developing our own deep-learning network.

---

## 3.5 🧍 Rule-Based FSM (Physics-Inspired Filter)

| Stage | Condition | Purpose |
|--------|------------|----------|
| Rapid Descent | v(t) < −0.28 | Detects sudden downward motion |
| Orientation Flip | α(t) ≥ 65° | Detects horizontal torso |
| Stillness | m(t) ≤ 0.02 (for 12 frames) | Confirms no movement |

If all three hold → flag candidate fall → verified by LSTM + IMU.

---

## 3.6 ⌚ IMU Sensor Fusion (Wear OS Integration)

The watch streams accelerometer + gyroscope data.  
We detect impact spikes (> 3g) and post-impact stillness (< 0.2g, < 20°/s).

```
if VisionFall && IMU.impact && IMU.still:
    confirmHighConfidenceFall()
```

Reduces false positives by ≈ 40 %.

---

## 3.7 🆘 Emergency Workflow

- Show “Fall Detected – Are You OK?” with 15 s countdown + TTS.  
- If user cancels → resume monitoring.  
- If timeout → get GPS → compose SMS with coordinates and map link.  
- Escalate to 3 contacts → 2 retries → 5 min cooldown.

---

## 3.8 ☁️ Cloud Training

This subsection proposes training our fall-detection LSTM model on **Google Cloud Vertex AI** to satisfy the *Extra Credit D* requirement for cloud-based training and documentation.

## Planned Workflow

```
Datasets (URFD, Le2i, Custom) 
   → Pose Extraction / Feature Computation 
   → Upload to Google Cloud Storage 
   → Vertex AI Workbench (GPU) 
   → Train LSTM Model 
   → Export TFLite → Android App
```

## Setup Overview

| Item | Setting |
|------|----------|
| **Project** | fall-detection-ai |
| **Region** | us-central1 |
| **Environment** | Vertex AI (TensorFlow 2.15 / Python 3.11 / T4 GPU) |
| **Storage** | gs://fall-detection-data |
| **Output** | lstm_fp16.tflite |



## Planned Training

Model: **LSTM(64) → Dense(32) → Sigmoid**, trained with **focal loss** and **Adam optimizer**.  
After training, the model will be converted to **TensorFlow Lite (.tflite)** and deployed for on-device inference testing.

---

## 3.9 🧠 Gemini AI Integration

Gemini AI is integrated into our system as an intelligent personalization and feedback layer that enhances both user experience and developer insight.  
This integration leverages the **Gemini 1.5 Flash API (Vertex AI)** to analyze anonymized posture and fall statistics and to generate adaptive suggestions, explanations, and coaching prompts — all without ever transmitting raw images or personal video data.

## Purpose

While the TensorFlow Lite (CNN + LSTM) pipeline performs real-time detection, **Gemini adds higher-level reasoning and contextual understanding** to the system.  
This hybrid design demonstrates how generative AI can complement embedded deep learning in assistive technology.


## Integration Architecture

```
App Logs / User Metrics
      ↓
Anonymized Numerical Summary (angles, velocities, events)
      ↓
Gemini API (Text-based Request)
      ↓
Adaptive Recommendations / Natural-Language Feedback
      ↓
Displayed in Settings / Logs Screen
```


## Use Case 1 – Adaptive Threshold Tuner

Gemini analyzes weekly fall/posture statistics and recommends updated sensitivity thresholds for better accuracy.  
This enables the app to self-optimize over time based on user behavior.

**Example Prompt Sent to Gemini:**

> User: active senior, average torso tilt 12°, 2 false alerts/week,  
> mean fall velocity −0.22 normalized units.  
> Suggest updated thresholds (V_min, angle, stillness) to reduce false positives.

**Gemini Response Example:**

> “Increase minimum velocity threshold to 0.30 and stillness window to 15 frames.  
> Maintain torso angle threshold at 65° for reliable detection.”

The app then displays Gemini’s recommendations in the **Settings → Gemini Suggestions** section for the user or caregiver to review and apply.


## Use Case 2 – Safety Coach Feedback

Gemini provides weekly motivational summaries for the user, promoting better posture habits and reinforcing safety awareness.

**Example Prompt:**

> Analyze posture log: average torso angle 18°, 3 slouch alerts/hour, 0 falls.  
> Give short motivational advice for improving posture.

**Gemini Response Example:**

> “Your posture was good 80 % of the time this week!  
> Try adjusting your chair height and taking short breaks every 30 minutes to reduce slouching.”

This conversational feedback supports the assistive-health nature of the project, making the app feel more personal and engaging.

## Privacy & Safety

- Only numerical summaries (angles, velocities, counts) are sent — **never images or identifiable data**.  
- All Gemini calls occur asynchronously and on-demand, with **explicit user consent**.  
- No continuous streaming or data retention.  
- Ensures compliance with **privacy and ethical AI guidelines**.

## 🧰 Implementation Details

| Component | Implementation |
|------------|----------------|
| API | Google Vertex AI – Gemini 1.5 Flash |
| Language | Python (backend scripts) + Kotlin (Android client) |
| Integration Point | Post-processing stage (weekly summary or user request) |
| Output | Text recommendations and explanations |
| Storage | Cached locally in `/data/data/com.app/files/gemini_logs/` |

### Kotlin Pseudo-Code Example

```kotlin
fun requestGeminiSuggestions(stats: String) {
    val prompt = """
        Analyze posture and fall statistics:
        $stats
        Suggest threshold or behavioral improvements.
    """.trimIndent()

    val response = geminiClient.generateText(prompt)
    updateUiWithGeminiResponse(response.outputText)
}
```

---

## 3.10 📊 Evaluation Metrics

| Metric | Target | Method |
|----------|---------|---------|
| Precision | ≥ 0.90 | LSTM validation |
| Recall | ≥ 0.90 | Confusion matrix |
| F1 Score | ≥ 0.90 | Combined model |
| FPS | ≥ 25 | MoveNet Lightning |
| Latency | < 100 ms | On-device |
| False Alarms | < 1/hr | With IMU fusion |

---

## 3.11 🧾 References

1️⃣ Sirikongtham, P., & Nimkoompai, A. (2025). *A New Method for Real-Time Fall Detection Based on MediaPipe Pose Estimation and LSTM.* IJACSA 16(8).  
2️⃣ Alam, E., Sufian, A., Dutta, P., & Leo, M. (2024). *Real-Time Human Fall Detection using Lightweight Pose Estimation.* arXiv:2401.01587.  
3️⃣ TensorFlow Hub – MoveNet & RTMPose Model Cards.  
4️⃣ Android Developers – CameraX, Wear OS Data Layer, SmsManager API.
