# Problem Motivation

Falls are the leading cause of injury-related hospitalization among older adults.  
Poor posture and unmonitored movement patterns often lead to muscle fatigue and eventual falls.  
Existing assistive solutions have serious drawbacks:

- **Wearable sensors** must be worn, charged, and maintained by the user.  
- **Cloud-based AI** sends private video to remote servers, introducing privacy risk and latency.

This project proposes an Android application that performs **pose estimation locally on the device**, combining real-time camera data and optional smartwatch motion data to continuously monitor posture and instantly detect falls.

---

## Objective

The system will:

- Monitor posture in real time using the phone’s camera and detect slouching through body-angle analysis.  
- Detect falls based on rapid vertical motion, torso rotation, and post-impact stillness.  
- Alert caregivers automatically through a 10–15 s “I’m OK?” countdown followed by SMS + GPS notification if unanswered.  
- Fuse IMU signals from a Wear OS watch (accelerometer + gyroscope) to confirm fall events under low-light or occluded conditions.  

---


## Key Features

| Feature | Description |
|----------|--------------|
| **On-Device Pose Estimation** | TensorFlow Lite MoveNet / BlazePose / RTMPose models run asynchronously; no data leaves device. |
| **Posture Monitoring** | Calculates neck-shoulder-hip angles; vibrates or speaks when slouch persists. |
| **Fall Detection** | Detects three stages: rapid descent → torso flip → stillness (~2 s window). |
| **Emergency Workflow** | Shows “I’m OK?” dialog; if ignored, sends SMS with GPS link to contacts. |
| **Wear OS Fusion (Optional)** | Adds impact and motion sensors from smartwatch for higher accuracy. |

---

## Expected Impact

- **Real-time protection:** Detects falls within milliseconds.  
- **Privacy:** Inference performed on-device (no video upload).  
- **Accessibility:** Voice prompts + vibration feedback.  
-  **Scalability:** Runs on any Android device with CameraX and TensorFlow Lite.  

---

# Section 1.1 – Input

### Data Sources

| Input Type | Description |
|-------------|--------------|
| **Primary Camera Feed** | RGB frames (~30 FPS) captured via CameraX ImageAnalysis API. |
| **Optional IMU Stream** | Accelerometer (ax, ay, az) + Gyroscope (ωx, ωy, ωz) from phone or Wear OS watch. |

### Operating Conditions

- **Lighting:** Indoor light ≥ 100 lux (prefer daylight or soft LED).  
- **Camera Angle:** within ±10° of vertical.  
- **Distance:** person ≈ 2–3 m from phone.  
- **Frame Stability:** tripod or stable surface recommended.  
- **Privacy:** no face recognition or storage of raw video.  

### Data Flow
```
CameraX (YUV frames)
   ↓
TensorFlow Lite Pose Model (MoveNet/BlazePose)
   ↓
Body Keypoints (x, y, confidence)
   ↓
Posture/Fall Algorithm
```

# Range of Input Scenarios — How the System Sees the World

This section describes the categories of visual and sensor inputs the system processes, organized by scenario type.

---

## 1. Standing Upright – Baseline Input

- **Description:** Baseline posture used for calibration.  
- **Pose Characteristics:** Torso vertical (≈ 0°), minimal movement.  
- **Purpose:** Serves as the reference for all posture comparisons.
<img width="1024" height="1536" alt="Copilot_20251020_230422" src="https://github.com/user-attachments/assets/0e9835bb-a0d5-4c00-b40b-e011fe76ae9b" />

---

## 2. Mild Slouch – Posture Monitoring with Angle Calculation

- **Description:** User seated with torso angle ≈ 20–25° from vertical.  
- **Computation:** System measures shoulder–hip alignment deviation.  
- **Action:** Generates gentle “Sit upright” feedback when threshold > 15°.

<img width="1024" height="1024" alt="Copilot_20251020_224152" src="https://github.com/user-attachments/assets/ea130c05-82ae-4588-b7dd-6a7c7e94baab" />

---

## 3. Rapid Sit-Down (Not a Fall) — Angle & Motion Analysis

- **Description:** Two-frame sequence representing a controlled descent → stable seated posture.  
- **Key Metrics:** Torso angle < 15°, hip descent velocity moderate (≈ 0.8 s total).  
- **Classification:** Intentional movement, not a fall.

<img width="1024" height="1024" alt="Copilot_20251020_224148" src="https://github.com/user-attachments/assets/b8175db2-503f-47e7-9a62-bd59eabf52d4" />

---

## 4. Actual Fall Sequence — Multi-Stage Detection

- **Phases:** Standing → Descent → Lying Still.  
- **Detection Rules:**  
  - Torso rotation > 65°  
  - Hip velocity > 0.8 m/s  
  - Stillness ≥ 12 frames  
- **Result:** 

<img width="1536" height="1024" alt="Copilot_20251020_225303" src="https://github.com/user-attachments/assets/90b79cb6-3700-475b-8b9b-d135de58f847" />
Triggers emergency workflow (SMS/GPS alert).

---

## 5. Occlusion / Partial Visibility — Landmark Confidence Handling

- **Description:** Only partial body visible (e.g., behind desk).  
- **Processing:** Visible joints weighted by confidence scores.  
- **Estimation:** Hidden joints inferred through spatial interpolation.

<img width="1024" height="1536" alt="Copilot_20251020_230016" src="https://github.com/user-attachments/assets/904c4746-4536-4807-8a04-6efb694dd2d4" />

---

## 6. Multi-Person Scene — Primary Subject Selection

- **Scenario:** Multiple skeletons detected simultaneously.  
- **Selection Logic:** Highest (confidence × proximity) score identifies primary subject.  
- **Behavior:** Non-primary subjects are dimmed or ignored to reduce interference.
<img width="1024" height="1536" alt="Copilot_20251020_224354" src="https://github.com/user-attachments/assets/9c9d03dc-7ebe-476e-8a03-eb98b6ffd2f8" />

---

# Section 1.2 – Output

### Real-Time Outputs

| Output Type | Description |
|--------------|--------------|
| **Pose Overlay UI** | White stick-figure skeleton on camera feed showing tracked keypoints. |
| **Posture Feedback** | Text label (“Good / Mild / Severe”), vibration pattern, optional voice prompt. |
| **Fall Alert Dialog** | Large modal with countdown circle (10–15 s) + “I’m OK” button. |
| **Emergency SMS** | Text message sent via SmsManager: “⚠️ Fall detected at 3:42 PM – Location: 37.7749° N, 122.4194° W – Map link.” |
| **Logs & Analytics** | Daily posture score, slouch duration, fall history with timestamps. |


---
