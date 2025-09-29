EduTrak CCTV Worker (sample)

This folder contains a sample Node.js worker that captures frames from an RTSP/USB camera, runs face detection & recognition using face-api (node-canvas) or OpenCV, and posts attendance to the Firebase Functions /recordAttendance endpoint.

Requirements:
- Node 18, npm
- For face-api.js in Node, you'll need node-canvas and tfjs-node; this can be heavy. Alternatively use a Python script with dlib/face_recognition and OpenCV.

Files:
- worker_sample.js — example structure with comments
- README.md — this file

Note: This is a sample to guide deployment. For production, use an edge device (Raspberry Pi 4) and optimize model loading and batching.
