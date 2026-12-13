# Sensors and IIO

| Sensor | DT compatible | Runtime binding | Bus/address | IRQ |
|---|---|---|---|---:|
| Bosch BMA253 | `bosch,bma253` | bmc150_accel_i2c | I2C 2 / 0x18 | 42 |
| Vishay VCNL4200 | `vishay,vcnl4200` | vcnl4000 | I2C 2 / 0x51 | 43 |

The sensor bus is defined as `/i2c-sensors`; SDA GPIO 6, SCL GPIO 7. In the 10 December diagnostic the VCNL4200 appeared in IIO under the driver name `vcnl4000`. Illuminance raw value 141 and scale 0.024000 were read; proximity raw value was zero in that snapshot. These are example readings, not a calibration or proof of proximity detection. Accelerometer IIO enumeration was also observed.

Sensor runtime power status was active at the diagnostic snapshot. Motion detection, orientation mapping, proximity thresholds, ambient-light accuracy, interrupts, wake behavior and power saving remain validation tasks.

## Earlier functional observations

The 7 December handover reports accelerometer readings and light/proximity response during covering and uncovering tests. This supplements the later IIO enumeration snapshot, but does not establish calibrated lux values, distance, orientation accuracy or wake reliability. Revalidation on the newer kernel candidate is pending.
