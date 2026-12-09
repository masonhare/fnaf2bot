<p align="center"><img width="667" height="283" alt="image" src="https://github.com/user-attachments/assets/6f788a6a-9f3e-4ef5-a1b8-f0587d036bdf" />

<h1 align="center">Jason Clone</h1>

A multithreaded autonomous gameplay bot for Five Nights at Freddy's 2 using C++, OpenCV, and native Win32 APIs, successfully completing 10/20 mode across multiple independent runs.

• Computer Vision & Screen-Based State Detection: Implemented screen capture using Win32 GDI (BitBlt, GetBitmapBits), OpenCV grayscale conversion, and normalized cross-correlation template matching (TM_CCOEFF_NORMED) with configurable similarity thresholds. Developed lower-latency detection routines using GetPixel, RGB channel comparisons, and color-based heuristics to identify animatronics and detect blackout events.

• Concurrent Programming & Timing-Based Control: Implemented a dedicated timing thread using std::thread, std::chrono::high_resolution_clock, mutex-based synchronization, and modular arithmetic (std::fmod) to coordinate recurring action windows and timing-sensitive gameplay operations.

• Autonomous Decision Logic & Resource Management: Engineered a rule-based control algorithm with conditional branching, gameplay-state feedback, and retry mechanisms to coordinate defensive actions, music box maintenance, flashlight battery conservation, and recovery from interrupted action sequences under stochastic game behavior.

• Native Input Automation & Calibration: Implemented keyboard and mouse event simulation using SendInput, keybd_event, mouse_event, and SetCursorPos. Developed interactive RGB sampling and coordinate calibration utilities, alongside difficulty-specific control configurations for Nights 1–5, Night 6, and 10/20 mode.

The current Windows-specific prototype is calibrated for a 1280×800 display configuration and requires manual recalibration for different display environments.

