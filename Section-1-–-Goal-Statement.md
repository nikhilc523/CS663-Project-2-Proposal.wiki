Falls are a leading cause of injury among seniors. Existing systems depend on wearables that must be charged, calibrated, and worn correctly—problems that limit real-world use.  
Our goal is to design a **privacy-first Android application** that uses a phone’s **camera** and optional **Wear OS watch sensors** to  

1. Monitor posture continuously.  
2. Detect falls in real time using on-device **pose estimation + temporal logic**.  
3. Trigger a **10–15 s “I’m OK?”** countdown and, if unanswered, send an **SMS alert with GPS** coordinates to caregivers.  
4. Fuse **Wear OS IMU** (accelerometer + gyroscope) data for greater reliability in low-light or occluded scenes.  

---

### Section 1.1 – Input  

| Source | Description |
|:--|:--|
| **Camera** | Live video stream (~ **30 FPS**) via **CameraX ImageAnalysis**; subject ≈ 2 m from device. |
| **Wear OS IMU (optional)** | Accelerometer + gyroscope (100–200 Hz). |
| **Operating Conditions** | Indoor lighting ≥ 100 lux; user facing camera within ±10°. Moderate background clutter tolerated. |
| **Constraints** | Requires camera, location, vibration, and SMS permissions. Best on devices with TFLite GPU/NNAPI support. |

**Typical Inputs**
1. Standing → Leaning → Falling sequence  
2. Fast sit-down (similar motion but no fall)  
3. Seated posture for slouch detection  
*(image placeholder: `images/input-sequence.png`)*  

---

### Section 1.2 – Output  

| Type | Description |
|:--|:--|
| **Visual** | Pose overlay + status banner (“Upright”, “Slouch”, “Fall Detected”). |
| **Dialog** | 10–15 s countdown modal with Cancel button (“Are you OK?”). |
| **SMS Alert** | If uncanceled → compose and send SMS with **GPS coordinates** via **SmsManager API**. |
| **Audio/Haptics** | TTS announcement + distinct vibration pattern for accessibility. |

*(image placeholder: `images/output-alert.png`)*  
