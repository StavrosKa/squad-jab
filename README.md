# Squat & Jab

Count your squats, punches and jumps with nothing but a webcam. It runs in the browser: no install, no account.

**[Open Squat & Jab](https://stavroska.github.io/squad-jab/)**

![Squat & Jab during a session: a skeleton on the big screen, the counts on the right](screenshot.jpg)

*The screenshot uses made-up body points and counts, not a real person.*

## How to use it

1. Open the page and allow the camera. The first time, it can freeze for about 15 seconds while it gets ready.
2. Step back 2 to 3 metres, until your whole body is in the picture. Put a light in front of you.
3. Squat, punch and jump in any order. Every 10 moves earn a star.
4. Press **End session**. Your totals are saved in your browser.

## What counts

| Move | Counts when |
|---|---|
| Squat | your knees bend below 100°, then straighten past 160° |
| Punch, left or right | your elbow bends below 110°, then straightens past 150° with your fist near shoulder height |
| Jump | your hips and both feet leave the floor, then land |

To change these limits, edit `MOVES` in `index.html`.

## Privacy

The camera picture is analysed on your device. It is never saved or uploaded. The page does download the MediaPipe library from jsDelivr.

## Run it yourself

```
python -m http.server 8000
```

Then open <http://localhost:8000>. There is nothing to build: the app is one file, `index.html`, plus the model next to it.

## Credits

Body tracking by Google's [MediaPipe Pose Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker). `pose_landmarker_lite.task` is Google's model.

## License

[MIT](LICENSE) for the code in this repository. The model, `pose_landmarker_lite.task`, belongs to Google and keeps its own license.
