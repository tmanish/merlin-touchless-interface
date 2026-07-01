# Merlin Touchless Interface

Control a screen with your eyes and your hand. No mouse, no touch, no special hardware. Just a webcam. Look at what you want, pinch your fingers to click.

## Try it now

**[tmanish.github.io/merlin-touchless-interface](https://tmanish.github.io/merlin-touchless-interface/)**

Open the link in Chrome or Firefox on a desktop or laptop and allow camera access when asked. Nothing to install.

![How Merlin works: calibrate with mouse clicks, look to point, pinch to click](merlin-how-it-works.png)

## How it works

Merlin reads two things from your webcam at the same time:

* **Your gaze** moves the cursor. Look at a spot on screen and the cursor goes there.
* **A pinch** clicks. Bring your thumb and index finger together to select whatever the cursor is resting on.

That is the whole interaction. Look to point, pinch to click.

## Using it, step by step

1. **Allow the camera.** Click **Enable camera and begin** and accept the browser's camera prompt.
2. **Calibrate.** Nine dots appear. Look straight at each one and click it a few times with your mouse, keeping your eyes on the dot. This teaches the app how your eyes map to the screen. A live readout shows when tracking starts working.
3. **A quick check runs.** After the dots, the app confirms your gaze signal is coming through before it continues. If it did not lock in, it will tell you and let you calibrate again.
4. **Look and pinch.** In the interface, look at a tile to highlight it, then pinch your thumb and index finger together to click it.

Two buttons sit in the top right:

* **Click mode** switches between pinching and dwelling. In dwell mode you simply rest your gaze on a tile for about a second to click it, no pinch needed. This is handy if pinching is difficult.
* **Recalibrate** starts the eye calibration over if tracking drifts.

## Getting the best tracking

Webcam eye tracking is sensitive to your setup. A few things make a big difference:

* Sit about an arm's length from the screen.
* Light your face from the front. A window or lamp in front of you is ideal. Avoid bright light behind you, which puts your face in shadow.
* Keep your head fairly still once you start. Let your eyes do the moving, not your head.
* Glasses are fine. Glare or reflections on the lenses are not, so adjust the angle if needed.
* Use a desktop or laptop. Phones are not supported.

If the cursor feels loose or jumpy, recalibrate with better lighting and a steadier head position.

## What to expect

Merlin is a working demo of a touchless way to control a screen, and it is honest about its limits:

* **It works best with large targets.** Webcam eye tracking is accurate to a general area, not a precise point. It is great for big buttons and broad regions, and not suited to small controls or dense layouts.
* **It suits someone who is set up for it.** There is a short calibration and a small learning curve, so it fits a kiosk, an accessibility setup, or a guided demo better than a quick drop in visit.
* **Your camera and lighting matter.** A good webcam and even front lighting give the best results. A poor setup will track poorly no matter what.

Within those bounds, the experience is real: look to point, pinch to click, no hardware beyond the webcam you already have.

## Where this could go

Gaze and pinch cover pointing and clicking. The natural next step is adding voice as a third input, so the three work together: look to aim, speak to command, pinch to confirm. Voice would carry the parts that pointing handles poorly, such as text entry, search, and shortcuts, while gaze and gesture keep your hands off the keyboard and mouse entirely. Combined, they point toward a genuinely robust hands free way to work, one that plays to each input's strength rather than asking any single one to do everything.

## Your privacy

Your camera is read inside your browser only. Your gaze and hand position are worked out on your own machine. No video or image is ever uploaded or saved anywhere. Close the tab and everything stops.

## Accessibility note

If pinching is hard, switch **Click mode** to dwell and select by resting your gaze on a target. The interface uses large tiles and clear highlighting so it stays usable when precise pointing is not possible.

## Built with

Merlin runs entirely in the browser using open tools loaded at page load:

* WebGazer.js for webcam gaze estimation.
* MediaPipe Hands, through TensorFlow.js hand tracking, for the pinch gesture.

No account, no server, no data leaves your device.
