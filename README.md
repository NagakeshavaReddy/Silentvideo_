# Silentvideo_
**Silent Video to Emotion Detection with Emoji Overlay**

This project detects human emotions from a silent video (without audio) using computer vision and deep learning techniques. It integrates OpenCV for face detection and DeepFace for facial emotion recognition, then overlays corresponding emoji icons on detected faces in the video.

Workflow of the Code:

Library Setup: Installs and imports required libraries (DeepFace, OpenCV, NumPy).

Data Handling:

Uploads a silent video (silent_video.mp4).

Uploads emoji images (happy.png, sad.png, angry.png, surprise.png, fear.png).

Face Detection: Uses Haar Cascade Classifier to detect faces in each frame.

Emotion Analysis: Applies DeepFace to identify dominant emotions (happy, sad, angry, surprise, fear).

Emoji Overlay: Draws bounding boxes and overlays the respective emoji image on each detected face.

Video Processing: Writes processed frames into an output video (output_emotion_detection.mp4).

Reporting: Generates an emotion summary report showing the percentage of detected emotions across the video.

Applications:

Human emotion recognition in silent videos.

Customer sentiment analysis (e.g., retail or events).

Surveillance and monitoring systems.

Interactive media & entertainment.
