# ML-Based-Sensor-Fusion-for-Intelligent-Obstacle-Avoidance

A Wi-Fi-enabled robotic rover built with an ESP32 DevKit and an ESP32-CAM. The main ESP32 hosts a local Wi-Fi Access Point and serves a responsive web dashboard for driving, viewing the live camera feed, and monitoring proximity sensors in real time.

**Key Features:**
- Web-Based Driving: Hold-to-move controls using keyboard (W, A, S, D) or on-screen touch buttons, driving dual L298N motor controllers.
- Multi-Sensor Obstacle Detection: Live distance readouts and visual caution/danger warnings from three HC-SR04 ultrasonic sensors (front, left, right) and a front-facing VL53L0X Time-of-Flight (ToF) sensor.
- Live Video Streaming: Integrates an MJPEG stream from a dedicated ESP32-CAM directly into the control page.
- Connection Watchdog: Automatically stops the motors if the web interface loses focus or the client connection times out.
