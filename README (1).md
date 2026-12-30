# FogScout

A small surveillance rover designed to sense fog, roam and report obstacles, built around an ESP32-S3 and a custom PCB.

**Status: design complete, not yet fabricated or tested on hardware.**

![FogScout PCB, angled view](assets/pcb-3d-angle.png)

## Why

Fog reduces visibility in places such as open-cast mines. FogScout is a small-scale prototype of a vehicle that checks conditions and reports them. Version 1 is meant for flat indoor floors.

## Version 1 goals

These are targets, not measured results.

- Classify conditions as clear, light fog or dense fog
- Stop before an obstacle and report it
- Detect being stuck and try to escape
- Show alerts on a Wi-Fi dashboard

## Parts

| Block | Part |
|---|---|
| Controller | ESP32-S3-DevKitC-1-N8R2 |
| Motors | 2 x N20 with encoders, two-wheel drive with caster |
| Motor driver | TB6612FNG |
| Fog sensing | TSAL6200 IR LED, BPW34 FA photodiode, MCP6001 amplifier |
| Humidity | SHT31-DIS |
| Orientation | LSM6DSOX module |
| Obstacles | HC-SR04 ultrasonic and two bumper switches |
| Power | 2S Li-ion with BMS, 2 A fuse, 1N5822 diode, 5 V buck module |

## Block diagram

```mermaid
flowchart LR
    BAT["2S battery"] --> PROT["Fuse and diode"]
    PROT -->|VBAT| DRV["TB6612FNG"]
    PROT -->|VBAT| BUCK["5 V buck"]
    BUCK -->|5 V| ESP["ESP32-S3 DevKitC"]
    BUCK -->|5 V| US["HC-SR04"]
    BUCK -->|5 V| LED["IR LED"]
    ESP -->|3.3 V| SENS["SHT31, IMU, amplifier, encoders"]
    DRV --> MOT["2 motors"]
```

## How fog sensing works

The IR LED shines into the air and droplets scatter some light back to the photodiode. The amplifier turns that small current into a voltage. The reading with the LED off is subtracted from the reading with it on. Humidity from the SHT31 helps separate likely fog from dust.

## Pin map

| Signal | GPIO |
|---|---|
| Photodiode amplifier, IR LED | 1, 4 |
| Ultrasonic TRIG, ECHO (through 1k/2k divider) | 5, 6 |
| Bumpers | 7, 15 |
| I2C SDA, SCL | 8, 9 |
| Motor A: PWM, IN1, IN2 | 10, 11, 12 |
| Motor B: PWM, IN1, IN2 | 13, 14, 38 |
| Motor driver standby | 39 |
| Encoders | 16, 17, 18, 21 |

## Simulation

The amplifier was simulated in LTspice with an ideal op-amp. A 0 to 10 uA pulsed input gives 0.3 V to 1.3 V at the output.

![Amplifier waveform](Simulation/waveform.png)

## PCB

Two-layer board designed in KiCad, with ground copper on both sides.

![FogScout PCB, top view](assets/pcb-3d-top.png)

## Repository

- `hardware/`: KiCad project
- `footprint_schematics/`: downloaded symbols and footprints
- `Simulation/`: LTspice files
- `schematic_diagrams/`: diagrams
- `firmware/`: fog detection code (untested)

## Next steps

- [ ] Check footprints and module pin orders against real parts
- [ ] Fabricate and assemble the board
- [ ] Calibrate the fog thresholds
- [ ] Write motor, obstacle and dashboard firmware

## Safety

Switch off the battery before connecting USB.
