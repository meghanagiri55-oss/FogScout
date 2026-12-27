# FogScout

A small surveillance rover that senses fog, roams, and reports obstacles, built around an ESP32-S3 and a custom PCB.

**Status: design stage (on paper). No hardware has been built or tested yet.**

## Why

Fog reduces visibility in places such as open-cast mines. FogScout is a small-scale prototype of a vehicle that checks conditions and reports them. Version 1 is meant for flat indoor floors, not a real mine.

## Version 1 goals

These are targets, not measured results.

- Classify conditions as clear, light fog or dense fog
- Stop at least 15 cm before an obstacle
- Detect being stuck within 2 seconds, and give up after three failed escapes
- Show fog level, obstacle and stuck alerts on a Wi-Fi dashboard
- Run for at least 30 minutes on one charge

## Vehicle

- Two driven wheels and one caster
- The PCB doubles as the chassis
- Battery mounted low, near the wheel axle

## Planned parts

| Block | Part | Interface |
|---|---|---|
| Controller | ESP32-S3 | Wi-Fi |
| Motors | 2 × N20 (6 V) with encoders | GPIO (encoders) |
| Motor driver | TB6612FNG | PWM and GPIO |
| Fog sensing | IR LED and photodiode (scatter method) with amplifier | GPIO and ADC1 |
| Humidity | SHT31 | I2C |
| Orientation | LSM6DSOX IMU | I2C |
| Obstacles | HC-SR04P ultrasonic and two bumper switches | GPIO |
| Power | 2S Li-ion with BMS, 3.3 V buck | |

## Power

```
2S Li-ion + BMS -> fuse -> reverse-polarity protection -> switch
    switch -> 5 V buck -> HC-SR04
          5 V buck -> 3.3 V regulator -> ESP32-S3, sensors, TB6612 VCC
```

- A full pack is 8.4 V, so motor PWM duty is limited to about 70%.
- All blocks share a ground, with motor current kept away from the fog circuit.

## Behaviour

Roam, detect, stop, report, avoid, then roam again. High IR scatter with high humidity suggests fog. High scatter in dry air suggests dust.

## Roadmap

- [ ] Write the spec
- [ ] Draw the block diagram
- [ ] Make the pin map and current budget
- [ ] Simulate the fog sensor circuit in LTspice
- [ ] Schematic (KiCad)
- [ ] PCB layout and design rule check
- [ ] Firmware

## Repository layout

```
docs/        spec, block diagram, pin map, current budget
simulation/  LTspice files
hardware/    KiCad project
firmware/    code
```
