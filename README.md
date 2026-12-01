# PoseTrackerNet

PoseTrackerNet is PoseTracker's own on-device human pose estimation model for mobile and web apps. It returns 39 keypoints of one person in real time, on the CPU of everyday Android phones and iPhones, and in the browser.

This repository holds the documentation and the benchmark. The model files are not here: see [Getting the model](#getting-the-model).

- PoseTracker (SDKs, hosted page and API): https://www.posetracker.com
- Model page: https://www.posetracker.com/model
- Benchmarks: https://www.posetracker.com/model/benchmarks
- Specification: https://www.posetracker.com/model/spec
- Documentation: https://docs.posetracker.com
- Model card on Hugging Face: https://huggingface.co/posetracker/posetrackernet

## What it does

- **39 keypoints of one person**: the 17 usual body points, plus heels and big toes, four neck points, ten points down the trunk (front and back) and the shoulder line.
- **Two sizes**: Lite (1.4 MB, the default) and Ultra (2.0 MB, a little more accurate, about 1.3 times the time).
- **Runs on the device** with LiteRT (TensorFlow Lite) on Android and iOS, and with LiteRT.js in the browser. The camera feed is not uploaded.

## Why it exists

A camera gives an app 33 ms per frame for everything: the pose model, the recognition of the movement, the feedback. Whatever the model takes is gone for the rest. PoseTrackerNet was built to leave room for what you build on top, on the phones people actually own.

## Benchmark in short

Measured by PoseTracker in November 2026. Full tables, protocol and limits: https://www.posetracker.com/model/benchmarks

| | PoseTrackerNet Lite, int8 | PoseTrackerNet Ultra, int8 | MoveNet Lightning, int8 | MoveNet Thunder, float |
|---|---:|---:|---:|---:|
| Keypoints | 39 | 39 | 17 | 17 |
| File | 1.4 MB | 2.0 MB | 2.9 MB | 12.6 MB |
| Samsung Galaxy A13, model alone, 4 threads | 9.6 ms | 12.7 ms | 14.3 ms | 80.3 ms |
| Samsung Galaxy A13, model alone, 2 threads | 17.4 ms | 23.5 ms | 19.7 to 21.5 ms | 116.7 ms |
| COCO val2017, 991 single persons, the 17 shared joints placed within 5 % | 0.844 | 0.862 | 0.814 | 0.875 |

With the camera running for 10 minutes on a warm Galaxy A13, Lite held the camera's rate of 29.6 frames per second on 2 threads.

In floating point PoseTrackerNet is not faster than MoveNet Lightning: its speed comes from its int8 files. MoveNet Thunder is more accurate on the 17 shared joints. The 22 other keypoints have no public human annotation to be measured against.

## Using it

The recommended way is through the PoseTracker SDKs, hosted page and API. They add what a pose network alone does not give: following the person, removing impossible keypoints, smoothing, and settings chosen for each phone.

In the SDKs, PoseTrackerNet is one option (version 0.3.9 or later, with an API key):

```tsx
<PoseTrackerProvider apiToken="YOUR_API_KEY" options={{ model: 'posetrackernet' }}>
  <WebViewPoseView drawSkeleton />
</PoseTrackerProvider>
```

On the hosted page, add `poseEngine=posetrackernet` to the URL. MoveNet remains the default model.

Guides for the web, React Native, Android and iOS: https://docs.posetracker.com

## Getting the model

The model files are on Hugging Face, with access on request, approved automatically once you accept the licence: https://huggingface.co/posetracker/posetrackernet

They are the network alone. With the raw files, the preparation of the picture, the decoding, the tracking and the smoothing are yours to write.

## Limits

- One person. With several people in the picture, one is followed.
- 2D keypoints. No hand or finger keypoints: the arm stops at the wrist.
- Not a medical device.

## Licence

PoseTrackerNet is proprietary. It is free to evaluate, to develop and test before going into service, and for non-commercial use. Commercial use requires a paid PoseTracker plan or a written agreement. Redistribution, retraining and distillation are not allowed.

Full text: https://www.posetracker.com/model/licence

An application that uses the model credits it: "Pose estimation by PoseTrackerNet — posetracker.com".

Questions and commercial terms: contact@posetracker.com

PoseTrackerNet is made by PoseTracker, a product of Movelytics (Bidart, France).
