# MeshCore Antenna Leveling System

## Overview

This project adds an accelerometer-based antenna leveling feature to MeshCore firmware.

It is designed specifically for repeater installations where the antenna is rigidly attached to the enclosure containing the MeshCore board and accelerometer.

Because the antenna and enclosure form a single mechanical assembly, measuring the enclosure's orientation allows the installer to determine the antenna's alignment.

The system provides intuitive directional guidance to help installers adjust the antenna to its intended vertical position.

The implementation is based on MeshCore firmware v1.19.0.

## 1. Hardware

The system has been developed and tested using:

- RAK WisBlock RAK3401
- RAK12032 accelerometer module (ADXL313)
- RAK13302 1 W amplifier
- Antenna mechanically attached to the repeater enclosure

Development environment:

- Visual Studio Code
- PlatformIO
- MeshCore firmware v1.19.0

The accelerometer is installed inside the enclosure containing the MeshCore board.

## 2. Operating Principle

The RAK12032 accelerometer measures the direction of gravity relative to the repeater enclosure.

The system uses two independent calibration references:

1. A gravity reference defining the desired vertical alignment.
2. A right-direction reference defining the physical orientation of the enclosure.

These references allow the firmware to calculate two directional correction components:

- Forward / Backward
- Left / Right

The correction directions are relative to the enclosure, not geographic north.

This eliminates the need for a compass or GPS.

The system assumes that the antenna maintains a fixed mechanical orientation relative to the enclosure.

## 3. Available Commands

### 3.1 calibrate level

Command:

`calibrate level`

Purpose:

Records the reference gravity vector corresponding to the desired vertical alignment of the enclosure-mounted antenna.

Procedure:

1. Position the antenna and enclosure assembly in its intended vertical orientation.
2. Execute `calibrate level`.
3. The firmware records the accelerometer reference vector.
4. The calibration is saved in persistent storage.

Example response:

```text
OK - accel calibrated (ref 0.593,-0.776,-0.004)
```

This calibration remains available after restarting the repeater or disconnecting its power supply.

### 3.2 level set right

Command:

`level set right`

Purpose:

Defines the physical right-hand direction relative to the enclosure.

This calibration is independent of the gravity reference established by `calibrate level`.

Procedure:

1. Start from the calibrated level position.
2. Tilt the enclosure toward its physical right side.
3. Execute `level set right`.
4. The firmware records the right-direction reference.
5. The configuration is saved in persistent storage.

The enclosure must be tilted sufficiently for the firmware to identify the direction.

If the movement is insufficient, the firmware may respond:

```text
tilt more to the right
```

Example successful response:

```text
OK - right direction (0.771,0.637)
```

Changing the right-direction reference does not modify the previously stored gravity calibration.

### 3.3 sensor get level

Command:

`sensor get level`

Purpose:

Provides real-time directional guidance for correcting the antenna's alignment.

The firmware calculates the required correction relative to the stored calibration references.

Example output:

```text
PUSH THE TOP OF THE MAST

Forward: 2.5 deg
Right: 1.3 deg
```

The directions indicate how the top of the antenna assembly should be moved to approach the calibrated position.

When the assembly reaches its calibrated alignment, the firmware reports:

```text
PUSH THE TOP OF THE MAST

Forward: 0.0 deg
Right: 0.0 deg

PERFECT LEVEL
```

The actual firmware output uses directional labels corresponding to the detected correction.

### 3.4 level show

Command:

`level show`

Purpose:

Displays the stored right-direction reference.

Example:

```text
right=(0.017,1.000,0.000)
```

This command is useful for verifying that the direction configuration has been stored and restored correctly.

## 4. Calibration Procedure

The recommended initial calibration sequence is:

### Step 1: Establish the vertical reference

Position the antenna and enclosure assembly in the desired vertical orientation.

Execute:

`calibrate level`

This establishes the gravity reference.

### Step 2: Establish the right-hand direction