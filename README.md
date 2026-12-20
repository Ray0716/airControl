<div align="center">
  <img src="logo.png" alt="AirControl logo" width="200">
  <h1>AirControl</h1>
  <p>Control your computer with hand gestures through a webcam, inspired by how the Apple Vision Pro handles input.</p>
  <img src="airControlDemo.gif" alt="AirControl demo" height="320">
  <br><br>
  <a href="https://vimeo.com/1046241035?share=copy">Watch the full demo</a>
</div>

## About

The Apple Vision Pro popularized controlling an interface with hand gestures instead of a mouse. AirControl brings that style of interaction to ordinary laptops and desktops using only a webcam.

It tracks one hand in real time, moves the system cursor with the hand, and turns pinches and a fist into clicks, drags, and a window-overview shortcut. It was also built with accessibility in mind, as an alternative input method for people who cannot comfortably use a mouse or keyboard.

**Built with:** Python, OpenCV, MediaPipe Hands, PyAutoGUI

## How it works

1. **Capture:** OpenCV reads frames from the webcam and mirrors them so movement feels natural.
2. **Hand tracking:** MediaPipe Hands returns 21 3D landmarks for the hand in each frame.
3. **Cursor control:** The wrist landmark, shifted by a fixed offset, is mapped to screen coordinates. A small deadzone suppresses jitter when the hand is nearly still.
4. **Gesture detection:** Gestures are rules on landmark geometry. A pinch is detected when the Euclidean distance between two fingertips falls below a threshold. A fist is detected when all four fingertips sit below their middle knuckles. Click and fist triggers are debounced with a 0.5 s timer so one gesture fires one action.
5. **Actions:** PyAutoGUI sends the mouse and keyboard events to the operating system.

## Gestures

| Gesture | Action |
|---|---|
| Move your hand | Move the cursor |
| Pinch thumb and index finger | Click |
| Pinch thumb and middle finger (hold) | Press and hold the mouse button to drag; release to drop |
| Make a fist | Show all open windows (sends `Ctrl+Up`, which is Mission Control on macOS) |

## Getting started

Requires Python 3.11 and a webcam. Tested with MediaPipe 0.10.20.

```sh
git clone https://github.com/Ray0716/airControl.git
cd airControl
python -m venv myenv
source myenv/bin/activate        # Windows: myenv\Scripts\activate
pip install -r requirements.txt
python handGestureTest.py
```

Press `Esc` in the camera window to quit. On macOS you must grant your terminal Camera and Accessibility permissions (System Settings, Privacy & Security) so the program can see the camera and control the cursor.

`webcamTest.py` is a minimal script that only opens the camera, which is useful for checking that your webcam works before running AirControl.

### Tips

- Keep your whole hand visible, with your palm facing the camera.
- Pinches register more reliably if you rotate your hand slightly to the left (to the right for your left hand).
- The cursor offset is tuned for the right hand. For the left hand, change the x offset in `handGestureTest.py` from `-0.1` to `0.1`.

## Limitations

AirControl is a prototype, and these are its known weaknesses:

- **Fixed thresholds.** Pinch and fist detection use hand-tuned constants measured in normalized image units. They do not account for hand size or distance from the camera, so a gesture that works at one distance may fail at another.
- **Orientation sensitivity.** The distance-based rules were tuned for a palm facing the camera and degrade as the hand rotates.
- **No quantitative evaluation yet.** I have not measured recognition accuracy, latency, or how it compares to a mouse in speed, errors, or fatigue.
- **Platform assumptions.** The fist shortcut is macOS-specific, and the cursor offset is hand-specific.

## Next steps

- Normalize pinch distance by palm size so thresholds hold across distances and users.
- Replace hand-set thresholds with a calibration step, or a learned gesture classifier.
- Run a small user study that compares gesture control to a mouse on pointing and clicking tasks, measuring completion time, error rate, and arm fatigue.
- Make gestures and their actions configurable.

## License

Distributed under the MIT License. See [LICENSE](LICENSE).
