# FogScout block diagrams

## Signals

```mermaid
flowchart LR
    FOG["Fog circuit<br/>IR LED, photodiode, SHT31"] <-->|"GPIO, ADC1, I2C"| ESP["ESP32-S3"]
    US["Ultrasonic<br/>HC-SR04"] <-->|"GPIO, echo divider"| ESP
    BUMP["Bumpers x2"] -->|GPIO| ESP
    ENC["Encoders x2"] -->|GPIO| ESP
    ESP <-->|I2C| IMU["IMU<br/>LSM6DSOX"]
    ESP -->|"PWM, GPIO"| DRV["TB6612FNG<br/>motor driver"]
    DRV --> M1["Motor 1"]
    DRV --> M2["Motor 2"]
    ESP -->|Wi-Fi| WEB["Web dashboard"]
```

## Power

```mermaid
flowchart TD
    BAT["2S Li-ion with BMS"] --> PROT["Fuse and reverse-polarity protection"]
    PROT --> SW["Switch"]
    SW -->|"6 to 8.4 V"| VM["TB6612 VM<br/>motor supply"]
    SW -->|"6 to 8.4 V"| BUCK["5 V buck<br/>1 A or more"]
    BUCK -->|5 V| US["HC-SR04"]
    BUCK -->|5 V| REG["3.3 V regulator<br/>600 mA or more"]
    REG -->|3.3 V| LOAD["ESP32-S3, sensors,<br/>encoders, TB6612 VCC"]
```

All blocks share a common ground(GND).
