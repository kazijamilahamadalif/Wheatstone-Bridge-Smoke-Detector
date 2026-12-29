
# Wheatstone Bridge Smoke Detector

> *It sees smoke before you can smell it.*  
> **Course:** EEE141 – Electrical Circuits II (Fall 2026) | **Institution:** North South University (Group 11)

## Project Overview
A photoelectric smoke detector built around a **Wheatstone bridge** circuit. By comparing light intensity at a smoke-exposed sensor against a shielded reference sensor, the circuit detects resistance changes caused by smoke and triggers an audible alarm.

## Video Walkthrough
Watch the full project explanation and demonstration: **[Watch Project Video]([YOUR_VIDEO_LINK_HERE](https://drive.google.com/file/d/1L5-3I5SdGcYj_chDL5SweeC7FnMrYQZf/view?usp=sharing))**

## Poster & Circuit Diagram
![Wheatstone Bridge Smoke Detector Poster](poster.jpg)

## Components Used
- 2 × LDR sensors (1 smoke-sensing LDR, 1 shielded reference LDR)
- Wheatstone bridge resistors
- Balance-adjust rheostat
- Light source (lamp) & reflector inside an opaque enclosure (cardboard/paper)
- Comparator (LM358) & NPN transistor
- buzzer/alarm
- DC battery and connecting wires

## How It Works
1. Smoke Entry: Smoke enters the lower detection chamber through side/bottom air vents.
2. Optical Sensing: A lamp directs light toward a reflector and photoelectric sensor, while the reference sensor remains shielded from smoke.
3. Bridge Imbalance: Smoke alters the light reaching the active LDR, shifting its resistance and creating a voltage difference across the Wheatstone bridge.
4. Alarm Activation: The differential signal drives the switching/relay stage to energize the alarm circuit and sound the buzzer.

## Key Benefits
- Early Detection: Optical sensing reacts to smoke particles before odor is noticeable.
- Reference Comparison: Using a shielded reference sensor helps distinguish smoke-induced changes from baseline conditions.
- Adjustable Sensitivity: A balance-adjust rheostat lets you calibrate the bridge equilibrium point.
