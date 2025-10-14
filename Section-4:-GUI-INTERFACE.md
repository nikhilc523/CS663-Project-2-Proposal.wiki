
## Section 4: GUI INTERFACE

The graphical user interface (GUI) is designed to provide intuitive interaction, accessibility for seniors, and clear visualization of posture and fall events.
The app is developed using **Jetpack Compose** and follows **Material Design** principles.

---

### Overview of Screens and Interactions

1. **Home Screen**

   * Displays live camera feed with real-time pose overlay (stick-figure visualization).
   * Status indicator showing “No Issues,” “Slouch Detected,” or “Fall Detected.”
   * Floating Action Button (FAB) for quick navigation to settings.
   * Background processing for pose estimation and posture monitoring.

2. **Posture Screen**

   * Shows real-time posture metrics (neck–shoulder–hip angles).
   * Provides textual feedback such as “Upright,” “Mild Slouch,” or “Severe Slouch.”
   * Includes a small chart or timeline of recent posture states.
   * Triggers subtle haptic feedback for sustained poor posture.

3. **Fall Detected Dialog**

   * Appears automatically when a fall is detected.
   * Shows a 10–15 second countdown labeled “I’m OK?”
   * If the user taps **“I’m OK”**, monitoring resumes.
   * If no response, triggers the **Emergency Workflow** (SMS + GPS alert).

4. **Emergency Settings Screen**

   * Allows user to register up to three emergency contacts.
   * Adjustable countdown time (default 10–15 seconds).
   * Options for enabling vibration, TextToSpeech, and alert escalation.
   * Toggle for optional **Wear OS Smartwatch Integration** (IMU fusion).

5. **Logs Screen**

   * Displays recorded posture and fall events.
   * Each log includes timestamp, event type, and user response (if any).
   * Option to export logs or clear history.

---

### Accessibility Features

* **High-contrast theme:** Large fonts and clear color coding for warnings.
* **Audio feedback:** TextToSpeech announces key events like “Fall detected” or “Good posture.”
* **Haptic feedback:** Single buzz for posture alerts, triple buzz for falls.
* **Dynamic text scaling:** Supports Android system-wide font size adjustments.
* **Simplified navigation:** Minimal buttons and large interactive targets.

---

### GUI Implementation Notes

* Developed with **Jetpack Compose** and **Material 3 Design Components**.
* Uses **Canvas** overlay for drawing pose landmarks and stick figures.
* Integrates **LiveData / StateFlow** to update UI reactively based on pose model outputs.
* Incorporates **CameraX PreviewView** and **ImageAnalysis** pipelines for live inference.

---

### Example GUI Diagrams

**Mock Interface Images:**

```
images/gui-home.png
```

*(Home screen showing live camera feed and pose overlay.)*

```
images/gui-alert.png
```

*(Fall detection dialog with “I’m OK?” countdown.)*

```
images/gui-settings.png
```

*(Emergency settings screen for contact registration and countdown adjustment.)*

---

### Summary

This section defines the user interface design and interaction model of the posture monitoring and fall detection app.
The GUI emphasizes **clarity, accessibility, and real-time feedback**, ensuring usability for senior users while maintaining responsive and privacy-preserving on-device functionality.

---

Would you like me to generate **Section 5 (References + Appendix format for GitHub Wiki)** next so your entire proposal is ready for upload?
