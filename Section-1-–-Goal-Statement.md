Perfect — let’s refine **Section 1** into the same consistent **GitHub Wiki `##` / `###` format** (so it matches your Section 2–4 layout).
You can copy-paste this block directly into your GitHub Wiki — it will render cleanly without tables breaking or headers disappearing.

---

## Section 1: GOAL STATEMENT

### Problem Description

Falls are one of the leading causes of injury among senior citizens. Traditional fall-detection systems rely on wearable sensors that need charging, calibration, and user compliance.

Vision-based systems using smartphone cameras provide a more non-intrusive, real-time solution, but many existing implementations depend on **cloud-based AI models**, creating **privacy** and **latency** issues.

The goal of this project is to build a **privacy-preserving mobile application** that can:

* Monitor posture continuously using **on-device pose estimation**
* Detect falls in real time through **temporal analysis** of body keypoints (hips, shoulders, torso)
* Alert emergency contacts via **SMS** with GPS coordinates if the user does not respond to a 10–15 second *“I’m OK?”* prompt
* Optionally integrate **Wear OS smartwatch IMU** (accelerometer + gyroscope) data to improve reliability in low-light or occluded conditions

---

### Section 1.1: INPUT

#### Input Type

* **Primary Input:** Live video stream from the rear camera using the **CameraX ImageAnalysis API (~30 FPS)**
* **Optional Input:** IMU sensor stream (accelerometer + gyroscope) from a paired **Wear OS smartwatch**

---

#### Operating Conditions

* Indoor environment with at least 100 lux (moderate lighting)
* User facing within ±10 degrees of camera plane
* Subject 2–4 meters from device
* Moderate background clutter tolerated due to keypoint-based inference
* Clothing with clear contrast against background improves accuracy

---

#### Constraints

* Works best on smartphones capable of real-time inference (~30 FPS) using TensorFlow Lite models
* Requires the following Android permissions:

```
CAMERA
ACCESS_FINE_LOCATION
VIBRATE
SEND_SMS
```

---

#### Example Inputs

* Standing → Sitting → Leaning → Falling sequence
* Normal bending vs. true fall (for false-positive testing)
* Posture monitoring while sitting or working at a desk

**Example Diagram:**

```
images/input-sequence.png
```

*(Frame sequence showing a fall event.)*

---

### Section 1.2: OUTPUT

#### Primary Output

**Visual Feedback (On Screen):**

* Real-time stick-figure overlay from the pose-estimation model
* Status messages: *“Slouch Detected,” “Fall Detected,” or “No Issues.”*

**Post-Fall Event:**

* 10–15 second *“I’m OK?”* countdown dialog
* If user does not cancel → automatic SMS with GPS coordinates to registered emergency contacts

---

#### Output Modalities

* **On-Screen Message:** TextView inside a ScrollView
* **Audio Notification:** TextToSpeech API announces “Fall detected. Please confirm if you are okay.”
* **Vibration Pattern:** Single buzz = slouch alert; Triple buzz = fall alert

**Example Diagram:**

```
images/output-alert.png
```

*(Fall-alert dialog and message-flow illustration.)*

---

