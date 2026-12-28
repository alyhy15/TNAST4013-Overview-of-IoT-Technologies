# TNAST4013 – Overview of IoT Technologies

Course projects for TNAST4013 at the Military Technical College.

## Smart Gate (البوابة الذكية)

An Arduino gate that opens by itself when something comes close. An HC-SR04 ultrasonic sensor measures the distance and an I2C LCD shows it. When the distance is under 20 cm, an SG90 servo lifts the barrier, a buzzer beeps five times and an LED turns on.

**Team:** Huthaifa Al-Farei (idea) · Faisal Al-Maqbali (components & wiring) · Mohammed Al-Yahyai (code & demo)

### Simulation

[`smart-gate-simulation/index.html`](smart-gate-simulation/index.html) is an interactive simulation of the circuit. Open it in any browser:

- Move the car toward the sensor, or press **Auto demo**.
- Watch the wiring, the running line of code and the barrier react.
- Press a wire name under the circuit to highlight that wire.
- The timing follows the real sketch: 5 beeps, then `delay(5000)` before the next reading.

### Wiring

| Part | Pin | Arduino |
| --- | --- | --- |
| HC-SR04 | Trig / Echo | D2 / D3 |
| SG90 servo | Signal (orange) | D6 |
| Buzzer | + | D7 |
| LED + 220 Ω | Long leg | D8 |
| LCD 16×2 I2C | SDA / SCL | A4 / A5 |
| All parts | VCC / GND | 5V / GND |
