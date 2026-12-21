# DEATH Face Scanner

Browser camera and MediaPipe face-landmark capture prototype with multi-pose capture and JSON/OBJ export controls.

## Try it

Serve this folder locally, for example with `python3 -m http.server 8000`, then open localhost:8000 in a modern browser. Grant camera access only when you want to capture. The source downloads MediaPipe runtime/model assets from jsDelivr and Google storage. This archive contains the scanner code only: no face photographs, saved landmark JSON, or personal avatar models. The scanner is not a full textured 3D reconstruction pipeline.

## Browser checks

Tested camera start, the no-face state, and camera stop using a simulated camera. Real-face capture and model export are unverified.
