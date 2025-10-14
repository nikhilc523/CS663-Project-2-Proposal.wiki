The graphical user interface (GUI) is designed to provide intuitive interaction, accessibility for seniors, and clear visualization of posture and fall events.

---

### Overview of Screens and Interactions

1. **Home Screen**

   * Displays live camera feed with real-time pose overlay (stick-figure visualization).
   * Status indicator showing “No Issues,” “Slouch Detected,” or “Fall Detected.”
   * Floating Action Button (FAB) for quick navigation to settings.
   * Background processing for pose estimation and posture monitoring.

<img width="1024" height="1024" alt="Gemini_Generated_Image_h2pnbqh2pnbqh2pn" src="https://github.com/user-attachments/assets/4101408e-7dea-439b-b10c-4212664c3b45" />



2. **Posture Screen**

   * Shows real-time posture metrics (neck–shoulder–hip angles).
   * Provides textual feedback such as “Upright,” “Mild Slouch,” or “Severe Slouch.”
   * Includes a small chart or timeline of recent posture states.
   * Triggers subtle haptic feedback for sustained poor posture.

<img width="306" height="573" alt="Screenshot 2025-10-14 at 1 39 08 AM" src="https://github.com/user-attachments/assets/d8ef44cd-7b55-4dad-ac55-1b3beb1112bd" />

3. **Fall Detected Dialog**

   * Appears automatically when a fall is detected.
   * Shows a 10–15 second countdown labeled “I’m OK?”
   * If the user taps **“I’m OK”**, monitoring resumes.
   * If no response,triggers the **Emergency Workflow** (SMS + GPS alert).

<img width="380" height="579" alt="Screenshot 2025-10-14 at 1 39 13 AM" src="https://github.com/user-attachments/assets/53a7df1b-5821-4083-b923-14ae768b5d28" />

4. **Emergency Settings Screen**

   * Allows user to register up to three emergency contacts.
   * Adjustable countdown time (default 10–15 seconds).
   * Options for enabling vibration, TextToSpeech, and alert escalation.
   * Toggle for optional **Wear OS Smartwatch Integration** (IMU fusion).

<img width="312" height="574" alt="Screenshot 2025-10-14 at 1 39 19 AM" src="https://github.com/user-attachments/assets/a37cdf0e-c024-49ef-8432-5dfa76188234" />



5. **Logs Screen**

   * Displays recorded posture and fall events.
   * Each log includes timestamp, event type, and user response (if any).
   * Option to export logs or clear history.

<img width="416" height="571" alt="Screenshot 2025-10-14 at 1 39 24 AM" src="https://github.com/user-attachments/assets/0948fe19-916b-43ad-8750-2fe16e66120a" />

---



