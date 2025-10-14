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

## Assistive Technology Classification

| Category | Target Group | Problem Solved | Assistive Benefit |
|-----------|---------------|----------------|------------------|
| ✅ Approved Assistive Type | Senior Citizens | Fall injury risk & poor posture | Prevents accidents and automates emergency response |

This project meets the “Assistive Technology for Senior Citizens” criteria under **Project 2 Mobile Imaging Research.**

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

### Example Input Images

| Scene | Description |
|--------|--------------|
| images/input-upright.png | Senior standing upright — posture “Good”. |
| images/input-slouch.png | Senior leaning forward — posture “Warning”. |
| images/input-fall.png | Sequence of fall frames used for training and testing. |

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

### User Interfaces (Example)

- **Live Camera Feed:** Pose overlay + metrics (Angle 8°, FPS 30).  
- 🧍‍♂️ **Posture Screen:** Displays current angle and nudging status.  
- ⚠️ **Fall Detected Screen:** Countdown + emergency prompt.  
- ⚙️ **Settings:** Add contacts, set countdown duration, enable vibration/voice.  
- 📊 **Logs:** Scrollable list of posture/fall events.  

### Output Examples

| Mode | Visual Example | Description |
|-------|----------------|-------------|
| **Posture Monitoring** | images/output-posture.png | User shown live pose + angle feedback. |
| **Fall Detected** | images/output-alert.png | Countdown dialog before SMS alert. |
| **Emergency Sent** | images/output-sms.png | Message confirmation to caregiver. |

---
