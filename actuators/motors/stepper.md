# Arduino + NEMA 17 + L298N
## Step-by-step assembly and test guide

**Motor:** BQ 17HS8401  
**Driver:** L298N dual H-bridge  
**Controller:** Arduino (USB powered)  
**Motor supply:** 12 V bench power supply  
**Motor connector:** 6-pin JST-PH, 2.0 mm pitch

---

## 1. Identify the motor connector and pins

The motor has a 6-pin JST-PH connector. This is a six-position connector with 2.0 mm spacing (not a two-pin connector).

The motor is a bipolar stepper motor with:
- 2 independent coils
- 4 active motor wires
- 2 additional connector positions

### Identify the two coils with a multimeter

1. Disconnect the motor from everything.
2. Set your multimeter to resistance (Ω).
3. Measure all possible combinations of the six connector pins.
4. Identify the two pairs that show approximately 2.3 Ω.
5. The remaining pins should show open circuit (OL) to the other pins, if they are unused positions on your motor variant.

Record the results:

| Motor pins | Resistance | Function |
|---|---:|---|
| Pair 1 | ~2.3 Ω | Coil A |
| Pair 2 | ~2.3 Ω | Coil B |
| Remaining pins | OL | Unused / NC |

**Important:** Do not assume the wire colours or pin order. Different versions of the 17HS8401 exist. Use your own measurements.

### What are the other two pins for?

On the four-wire bipolar version, the two additional positions in the six-position connector can be unconnected (NC).

Some other six-wire stepper motor variants use additional wires as coil centre taps for unipolar operation.

These are not interchangeable configurations. A centre tap would show electrical continuity to the ends of its coil. Your multimeter measurements help distinguish them.

For the bipolar L298N configuration, only the four coil-end connections are needed.

---

## 2. Make the motor cable

Create a cable with:
- One six-position JST-PH female connector (2.0 mm pitch) for the motor.
- Four wires connected to the active motor pins.
- Four individual connections for the L298N output terminals.

Leave the two unused positions unconnected, if confirmed NC.

Label the four wires:
- Coil A1
- Coil A2
- Coil B1
- Coil B2

Check continuity from each JST pin to its corresponding cable end.

---

## 3. Connect the motor to the L298N

The L298N contains two H-bridges.

Each H-bridge controls one motor coil.

| Motor connection | L298N terminal |
|---|---|
| Coil A1 | OUT1 |
| Coil A2 | OUT2 |
| Coil B1 | OUT3 |
| Coil B2 | OUT4 |

The order within each pair determines rotation direction. If the motor rotates in the opposite direction, swap the two wires of one coil.

Never disconnect or reconnect motor wires while the driver is powered.

---

## 4. Connect the Arduino control pins

Connect the Arduino to the L298N:

| Arduino | L298N |
|---|---|
| D8 | IN1 |
| D9 | IN2 |
| D10 | IN3 |
| D11 | IN4 |
| GND | GND |

The pin order is important because it must match the order in the Arduino Stepper library constructor.

In our code:

`Stepper myStepper(200, 8, 9, 10, 11);`

---

## 5. Configure the L298N power supply

The L298N needs motor power and logic power.

### Motor power

Connect the bench power supply:

| Bench supply | L298N |
|---|---|
| +12 V | +12V / Vs |
| GND | GND |

### Logic power

For our chosen configuration:

1. Remove the L298N `5V-EN` regulator jumper.
2. Connect Arduino 5V to the L298N 5V terminal.
3. Ensure Arduino GND and L298N GND are connected.

The Arduino is powered independently through USB.

**Why remove the jumper?**

The jumper enables the L298N module's onboard 5 V regulator. Removing it allows an external regulated 5 V supply to power the logic circuit.

Do not connect two 5 V sources simultaneously.

### Final power architecture

| Component | Power source |
|---|---|
| Arduino | USB |
| L298N logic | Arduino 5 V |
| L298N motor stage | 12 V bench supply |
| Common ground | Arduino GND + L298N GND + bench supply GND |

---

## 6. Check the L298N enable jumpers

Make sure:
- ENA jumper is installed.
- ENB jumper is installed.
- The 5V-EN regulator jumper is removed.

ENA and ENB enable the two motor output channels.

---

## 7. Upload the Arduino test code

Install or include the Arduino Stepper library.

Start with a slow continuous rotation test.

```cpp
#include <Stepper.h>

// NEMA 17: 1.8 degrees per step
// 360 / 1.8 = 200 steps per revolution

const int stepsPerRevolution = 200;

// Connect Arduino pins D8, D9, D10, D11
Stepper myStepper(
  stepsPerRevolution,
  8, 9, 10, 11
);

void setup() {
  myStepper.setSpeed(5);
}

void loop() {
  // Rotate 200 steps clockwise
  myStepper.step(200);
}
```

Expected behaviour:
- The motor rotates continuously.
- Each `step(200)` command requests one complete revolution.
- At 5 RPM, one revolution takes approximately 12 seconds.

The `step()` function is blocking: the Arduino waits until the requested movement has finished before continuing.

---

## 8. Test clockwise and counterclockwise rotation

Once continuous rotation works, try the original tutorial sequence:

```cpp
#include <Stepper.h>

const int stepsPerRevolution = 200;

Stepper myStepper(
  stepsPerRevolution,
  8, 9, 10, 11
);

void setup() {
}

void loop() {

  // Rotate clockwise at 10 RPM
  myStepper.setSpeed(10);
  myStepper.step(stepsPerRevolution);

  delay(1000);

  // Rotate counterclockwise at 10 RPM
  myStepper.setSpeed(10);
  myStepper.step(-stepsPerRevolution);

  delay(1000);
}
```

Expected behaviour:

1. One full revolution clockwise.
2. Wait one second.
3. One full revolution counterclockwise.
4. Wait one second.
5. Repeat.

---

## 9. Troubleshooting

| Symptom | Possible cause |
|---|---|
| Motor vibrates but does not rotate | Incorrect coil pairing or input sequence |
| Motor barely moves | Insufficient or incorrect power |
| Motor makes rapid clicking sounds | Driver logic power or coil sequencing problem |
| Motor rotates in the wrong direction | Swap the two wires of one coil |
| Motor does not move at all | Check ENA/ENB, logic power and common GND |
| Driver becomes very hot | Excessive current or driver overload |

### Important electrical limitations

The 17HS8401 is rated at approximately 1.7 A per phase.

The L298N is not a current-regulating stepper driver. It has significant voltage losses and is not suitable for sustained operation at this motor's rated phase current.

The bench supply's total current reading is not the same as the current through an individual motor phase.

Monitor the driver temperature and do not leave a stalled motor energised. For prolonged operation, use a properly rated current-regulating stepper driver.