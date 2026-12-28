# ESP32 Motion Lab

### Interactive Hall Sensor & Bidirectional BLDC Motor Control Simulator

**[▶ Launch Interactive Demo](https://azadb2417.github.io/esp32-hall-motor-control/)**

An interactive engineering simulation exploring parallel Hall sensor acquisition, bidirectional brushless motor control, direction reversal, fault handling and real-time signal monitoring.

The simulator runs entirely within a web browser and requires no installation, external libraries or physical hardware.

---

## Overview

What happens when a motor receives a reverse command while its shaft is still rotating? How should a controller respond when two opposing position sensors become active simultaneously?

These are some of the practical control scenarios explored in this project.

The simulator models an ESP32-based control system comprising two digital Hall sensors, a brushless DC motor and a bidirectional electronic speed controller (ESC).

A virtual linear mechanism provides a visual representation of movement, position detection and controller response.

## Quick Start

[Open the interactive simulator](https://azadb2417.github.io/esp32-hall-motor-control/)

Select **Run guided test** to watch a complete demonstration lasting approximately 20 seconds.

The automated sequence demonstrates:

1. Forward motor operation
2. A direction change requested during rotation
3. Controlled deceleration and neutral transition
4. Reverse motor operation
5. Hall sensor activation at both ends of travel
6. Automatic stopping and directional interlocking

Alternatively, take manual control and experiment with individual inputs.

## Key Features

| Feature | Description |
|---|---|
| BLDC Motor Visualisation | Animated rotor with variable speed and direction |
| Parallel Hall Inputs | Two digital sensor states sampled within the same simulation step |
| Bidirectional Control | Forward, reverse and neutral commands |
| Adjustable Speed | Interactive speed control from 10% to 100% |
| RPM Monitoring | Live simulated shaft speed |
| Automatic Position Detection | Hall sensor activation based on carriage position |
| Manual Override | Independent control of both Hall sensor inputs |
| Reversal Protection | Neutral interval and standstill confirmation before reversal |
| Fault Detection | Detection and latching of conflicting sensor states |
| Signal Monitoring | Rolling graphical display of sensor states, ESC commands and shaft speed |
| Event Logging | Timestamped controller events |
| CSV Export | Downloadable simulation data for further analysis |

## Control Architecture

The simulation separates sensor acquisition, control decisions, motor response and diagnostic monitoring.

| Component | Function |
|---|---|
| Hall Sensor A | Left-hand travel limit |
| Hall Sensor B | Right-hand travel limit |
| ESP32 Control Logic | Input evaluation, directional interlocking and fault management |
| Bidirectional ESC | Signed motor command representation |
| BLDC Motor | Simulated acceleration, deceleration and rotation |
| Diagnostic Monitor | Signal visualisation, event recording and data export |

## Hall Sensor Logic

The example uses two active-high digital Hall sensors connected conceptually to GPIO 18 and GPIO 19 on a classic ESP32.

Both inputs can be captured through a single GPIO input register snapshot, allowing the controller to evaluate their combined state.

| Hall A | Hall B | Controller Response |
|:---:|:---:|---|
| LOW | LOW | Movement permitted in either direction |
| HIGH | LOW | Reverse travel inhibited; forward travel permitted |
| LOW | HIGH | Forward travel inhibited; reverse travel permitted |
| HIGH | HIGH | Conflicting inputs; fault latched and ESC command set to neutral |

Once a fault has been latched, valid sensor conditions must be restored and the fault explicitly cleared before a new movement command is accepted.

## Direction Reversal

A change of direction involves more than reversing the motor command.

The simulated controller follows a defined sequence:

1. Detect the opposing direction request.
2. Set the ESC command to neutral.
3. Allow the simulated shaft speed to decrease.
4. Observe a minimum neutral interval of 300 ms.
5. Confirm simulated standstill.
6. Permit acceleration in the requested direction, subject to the active travel limits.

The neutral interval is an illustrative parameter. A physical implementation would require validation against the selected motor, ESC, mechanical load and available speed feedback.

## Suggested Test Scenarios

### Test 1 — Direction Reversal Under Motion

- Set the requested speed to 100%.
- Select Forward.
- Select Reverse while the motor is rotating.
- Observe the ESC command and shaft speed on the signal monitor.

**Expected behaviour:** The ESC command returns to neutral before reverse acceleration begins.

### Test 2 — Position Limit Detection

- Start forward movement.
- Activate Hall Sensor B manually.
- Attempt to continue moving forward.
- Select Reverse.

**Expected behaviour:** Movement towards the active limit is inhibited, whilst movement away from it remains available.

### Test 3 — Conflicting Sensor Inputs

- Start the motor in either direction.
- Select Test both HIGH.
- Restore valid sensor inputs.
- Select Clear fault.

**Expected behaviour:** The controller latches a fault, commands neutral and requires explicit recovery before accepting a fresh movement command.

### Test 4 — Speed and Signal Analysis

- Run the motor at different speed settings.
- Change direction and activate the Hall sensors.
- Select Export CSV.

**Expected behaviour:** The exported data records the relationship between sensor states, motor commands, simulated shaft speed and controller decisions.

## Simulation Parameters

| Parameter | Value |
|---|---|
| Target Controller | ESP32 |
| Motor Type | Brushless DC (BLDC) |
| ESC Type | Bidirectional |
| Hall Sensor Inputs | 2 |
| Illustrative GPIO Assignment | GPIO 18 and GPIO 19 |
| Maximum Simulated Speed | 1,800 RPM |
| Minimum Neutral Interval | 300 ms |
| Simulation Time Step | 10 ms |
| Signal Recording Rate | 20 Hz |
| Live Signal Window | 8 seconds |
| CSV Recording Window | Up to 120 seconds |

All numerical parameters are illustrative and can be adapted to suit a specific application.

## Technology

- HTML5
- CSS3
- JavaScript
- SVG-based motor and mechanism visualisation
- Client-side simulation and data processing
- Native CSV generation

The entire application is contained within a single HTML file.

## Running Locally

Download or clone the repository and open `index.html` in a modern web browser.

No package installation, build process, web server or external dependency is required.

## Physical Implementation

The control concepts demonstrated here can inform the development of an ESP32-based embedded system.

A hardware implementation would be developed around the actual application requirements, including:

- Motor torque, operating speed and duty cycle
- Supply voltage and available current
- ESC compatibility and reverse operating mode
- Hall sensor type, signal levels and switching frequency
- Mechanical stopping distance and load inertia
- Speed feedback and standstill detection
- Electrical protection and fault recovery
- Firmware timing and hardware commissioning

The present example uses external Hall sensors for position detection. Applications involving rotor position feedback or electronic commutation would require a different sensing and control architecture.

## Scope and Validation

This repository contains a browser-based software simulation designed to demonstrate and evaluate control behaviour.

It does not generate physical ESC signals or communicate with an ESP32 board. Motor dynamics are illustrative, and physical performance, electrical compatibility and protective functions require validation on the selected hardware.

---

**[Launch ESP32 Motion Lab](https://azadb2417.github.io/esp32-hall-motor-control/)**

Interactive motor control • Hall sensor simulation • Embedded systems
