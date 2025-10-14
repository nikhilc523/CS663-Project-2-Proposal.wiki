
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


### Example GUI Diagrams

**Mock Interface Images:**

```
images/gui-home.png
```

*(Home screen showing live camera feed and pose overlay.)*
<img width="416" height="571" alt="Screenshot 2025-10-14 at 1 39 24 AM" src="https://github.com/user-attachments/assets/2102bb65-842b-4af6-b06f-e912914ffd73" />
<img width="312" height="574" alt="Screenshot 2025-10-14 at 1 39 19 AM" src="https://github.com/user-attachments/assets/09c587cd-8afd-4d2c-8d98-e6cf0674b268" />
<img width="380" height="579" alt="Screenshot 2025-10-14 at 1 39 13 AM" src="https://github.com/user-attachments/assets/5362719c-5690-4c9a-ab4d-bcd36ee76985" />
<img width="306" height="573" alt="Screenshot 2025-10-14 at 1 39 08 AM" src="https://github.com/user-attachments/assets/6cf83f45-dad5-4e0b-aeb0-51328bf45bfc" />

```
images/gui-alert.png
```

*(Fall detection dialog with “I’m OK?” countdown.)*

```
images/gui-settings.png
```

*(Emergency settings screen for contact registration and countdown adjustment.)*

---

