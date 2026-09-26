# Troubleshooting Guide

This page documents the major issues identified during hardware and software testing of the AI-Based Real-Time Object Detection LED Alert System.

## Issue 1: LED does not turn ON

### Root Cause
Logic/placement error in source code, not a hardware fault.

### Fix
Moved the LED control inside the person_detected conditional block and verified the GPIO state using Serial output.

---

## Issue 2: False-positive detections in low-light conditions

### Root Cause
Training-data bias due to insufficient diversity in negative/background samples.

### Fix
Collected 40 additional low-light negative images, retrained the model, and increased the confidence threshold from 0.60 to 0.75.

---

## Issue 3: ESP32-CAM Brownout

### Root Cause
Inadequate power supply for the peak current demanded by the camera and Wi-Fi during inference.

### Fix
Switched to a dedicated 5V/2A external power adapter and added a decoupling capacitor.

---

## Issue 4: Tensor Arena Memory Overflow

### Root Cause
No standard process to reconfigure memory allocation whenever the AI model changes.

### Fix
Increased EI_CLASSIFIER_TFLITE_ARENA_SIZE to match the retrained model.

---

## Issue 5: Garbled Serial Monitor Output

### Root Cause
Configuration mismatch between the code and Serial Monitor baud rate.

### Fix
Standardised the baud rate to 115200 and documented the required Serial Monitor settings.

---

# General QA Practices

- Perform a logic walkthrough before deployment.
- Test the model under different lighting conditions.
- Document hardware power requirements.
- Resize the tensor arena after every model retraining.
- Verify Serial Monitor configuration before debugging.