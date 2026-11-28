# Prototype LED Module Test Checklist

## Test setup

- [ ] Current-limited bench supplies available
- [ ] DMM available
- [ ] Oscilloscope with 10x probes and short ground springs
- [ ] Differential probe or suitable isolated measurement method for LED rails
- [ ] Thermocouple or reliable temperature measurement
- [ ] Dummy LED/load available before connecting production LED packages
- [ ] Camera available for high-shutter-speed testing

## 1. Unpowered inspection

- [ ] Verify IC orientations
- [ ] Verify LED package orientation
- [ ] Verify 2N7002 pinouts
- [ ] Verify SI2302 pinouts
- [ ] Check all MOSFET gate-to-source resistances
- [ ] Check for shorts between every supply rail and ground
- [ ] Verify sense-resistor jumper defaults
- [ ] Verify compensation-capacitor jumper defaults
- [ ] Verify all test points are electrically connected
- [ ] Confirm all assembled component values

## 2. Power-up and startup behavior

- [ ] Measure MCU supply current
- [ ] Measure op-amp supply current
- [ ] Measure LED-rail current with PWM disabled
- [ ] Power up with LED packages disconnected
- [ ] Verify LEDs remain off during startup
- [ ] Verify LEDs remain off during MCU reset
- [ ] Verify LEDs remain off during firmware upload
- [ ] Verify LEDs remain off when MCU pins are high-impedance
- [ ] Verify 2N7002 gates are held low/off during reset
- [ ] Test MCU unpowered while LED rails are powered
- [ ] Test LED rails unpowered while MCU is powered
- [ ] Test watchdog-reset behavior
- [ ] Test behavior after communication loss
- [ ] Confirm no visible startup flash

## 3. Vref and PWM filtering

Measure:

- [ ] Filtered PWM voltage after the 1 kOhm resistor
- [ ] Each divided reference/drain node
- [ ] Each op-amp non-inverting input
- [ ] Each op-amp output
- [ ] Actual LED current

Test PWM codes:

- [ ] 0
- [ ] 1
- [ ] 2
- [ ] 16
- [ ] 64
- [ ] 128
- [ ] 192
- [ ] 230
- [ ] 255

Check:

- [ ] Vref versus PWM code
- [ ] PWM-to-Vref linearity
- [ ] Vref ripple at each code
- [ ] Vref settling time after code changes
- [ ] Vref sag with one channel connected
- [ ] Vref sag with two channels connected
- [ ] Vref sag with three channels connected
- [ ] Vref sag with four channels connected
- [ ] Crosstalk when one reference channel changes
- [ ] Vref accuracy across supply voltage
- [ ] Vref accuracy across temperature
- [ ] Vref behavior with the 2N7002 on
- [ ] Vref behavior with the 2N7002 off

### Vref loading check

With four 9.1 kOhm + 1 kOhm branches in parallel:

```text
Approximate load = (9.1 kOhm + 1 kOhm) / 4 = approximately 2.5 kOhm
```

With R1 = 1 kOhm, verify whether the filtered Vref node sags significantly below 3.3 V at full duty.

- [ ] Measure maximum filtered PWM voltage
- [ ] Measure maximum divided reference voltage
- [ ] Confirm whether 300 mA is reachable with a 1 Ohm sense resistor
- [ ] Confirm whether 150 mA, 99 mA, and 75 mA references are reachable

## 4. Vref noise and switching transients

Use a 10x probe with a short ground spring.

Measure:

- [ ] 2N7002 gate
- [ ] 2N7002 drain
- [ ] Op-amp non-inverting input
- [ ] Op-amp output
- [ ] Sense-resistor voltage
- [ ] LED current
- [ ] 3.3 V rail
- [ ] Op-amp supply rail
- [ ] LED supply rail

Test C3 values:

- [ ] DNP
- [ ] 1 nF
- [ ] 2.2 nF
- [ ] 4.7 nF

Look for:

- [ ] Drain-voltage spikes
- [ ] Op-amp input spikes
- [ ] Op-amp output ringing
- [ ] LED-current overshoot
- [ ] Oscillation
- [ ] Ground bounce
- [ ] Crosstalk between channels
- [ ] Excessive settling delay

## 5. Op-amp compensation testing

Test each selectable compensation-capacitor option.

- [ ] No compensation capacitor
- [ ] Lowest-value capacitor
- [ ] Intermediate capacitor
- [ ] Highest-value capacitor
- [ ] Step response with LED disconnected
- [ ] Step response with dummy load
- [ ] Step response with actual LED
- [ ] Stability at low current
- [ ] Stability at maximum current
- [ ] Stability during PWM transitions
- [ ] Stability during supply-voltage changes
- [ ] Check for sustained or decaying oscillation

## 6. Current-regulation testing

Use a dummy load before connecting production LED packages.

For each channel, measure:

- [ ] Current versus Vref
- [ ] Current at 25% brightness
- [ ] Current at 50% brightness
- [ ] Current at 75% brightness
- [ ] Current at 100% brightness
- [ ] Current accuracy
- [ ] Channel-to-channel current matching
- [ ] Current versus LED-rail voltage
- [ ] Dropout/headroom voltage
- [ ] Op-amp output voltage
- [ ] Current-regulator MOSFET gate voltage
- [ ] Current-regulator MOSFET temperature
- [ ] Sense-resistor temperature

### Sense-resistor options

- [ ] 1 Ohm option
- [ ] 0.5 Ohm option
- [ ] 0.33 Ohm option
- [ ] 0.25 Ohm option
- [ ] Verify effective resistance with a four-wire measurement
- [ ] Verify jumper selection does not short unintended resistors
- [ ] Verify selected current matches calculation
- [ ] Check sense-resistor power dissipation

At 300 mA:

| Sense resistor | Sense voltage | Power |
|---:|---:|---:|
| 1 Ohm | 300 mV | 90 mW |
| 0.5 Ohm | 150 mV | 45 mW |
| 0.33 Ohm | 99 mV | 30 mW |
| 0.25 Ohm | 75 mV | 22.5 mW |

## 7. Fault and abnormal-load testing

Use current-limited supplies and proceed cautiously.

- [ ] LED disconnected
- [ ] LED shorted
- [ ] Current-regulator MOSFET disconnected
- [ ] Current-regulator MOSFET gate disconnected
- [ ] One channel enabled while neighboring channels are disabled
- [ ] LED rail below LED forward voltage
- [ ] LED rail near minimum operating voltage
- [ ] LED rail near maximum operating voltage
- [ ] Op-amp saturation and recovery time
- [ ] Recovery after removing a short
- [ ] Behavior after removing and restoring the LED
- [ ] Verify no unintended excessive current

## 8. LED PWM testing

Measure the actual LED-current waveform.

- [ ] PWM frequency
- [ ] PWM duty-cycle accuracy
- [ ] Minimum PWM code
- [ ] One-count pulse behavior
- [ ] 50% duty behavior
- [ ] 99-100% duty behavior
- [ ] All four colors independently
- [ ] All four colors simultaneously
- [ ] Different brightness combinations
- [ ] Rapid brightness updates
- [ ] Current rise time
- [ ] Current fall time
- [ ] Incomplete turn-off
- [ ] Ghosting
- [ ] LED-rail ripple
- [ ] 3.3 V supply ripple during switching

## 9. Low-brightness and color performance

Compare ordinary PWM with hybrid dimming/current control.

- [ ] Minimum visible brightness
- [ ] Minimum stable current
- [ ] Turn-on threshold
- [ ] Turn-off threshold
- [ ] Brightness linearity
- [ ] Brightness repeatability
- [ ] Color shift at low brightness
- [ ] Color balance between channels
- [ ] Channel-to-channel matching
- [ ] Hysteresis during brightness ramps
- [ ] Flicker or beat artifacts
- [ ] Behavior near zero brightness

## 10. Camera testing

Test with:

- [ ] High shutter speeds
- [ ] Low shutter speeds
- [ ] Multiple frame rates
- [ ] Rolling-shutter camera
- [ ] Global-shutter camera, if available
- [ ] Low brightness
- [ ] Medium brightness
- [ ] Maximum brightness
- [ ] Static colors
- [ ] Rapidly changing patterns
- [ ] Multiple modules operating simultaneously

Look for:

- [ ] Banding
- [ ] Rolling bars
- [ ] Beat patterns
- [ ] Brightness variation across the image
- [ ] Color variation across the image

## 11. Thermal testing

Run worst-case conditions until temperatures stabilize.

- [ ] Full white
- [ ] Maximum current on one color
- [ ] Maximum current on all colors
- [ ] Highest realistic ambient temperature
- [ ] Lowest LED-rail voltage
- [ ] Highest LED-rail voltage
- [ ] Long-duration operation
- [ ] Measure LED package temperature
- [ ] Measure current MOSFET temperature
- [ ] Measure 2N7002 temperature
- [ ] Measure sense-resistor temperature
- [ ] Measure op-amp temperature
- [ ] Measure MCU temperature
- [ ] Measure connector temperature
- [ ] Identify PCB hot spots
- [ ] Record steady-state temperatures
- [ ] Determine safe maximum duty cycle

## 12. MCU, ADC, and firmware testing

- [ ] Hardware PWM frequency accuracy
- [ ] Hardware PWM duty accuracy
- [ ] Software PWM frequency accuracy
- [ ] Software PWM jitter
- [ ] CPU load with all software PWM channels active
- [ ] CPU load during communication
- [ ] ADC noise with LEDs off
- [ ] ADC noise during LED PWM
- [ ] ADC repeatability
- [ ] Reference-voltage feedback stability
- [ ] LED-rail measurement accuracy
- [ ] ADC input range and protection
- [ ] Firmware behavior with stale commands
- [ ] Firmware behavior after watchdog reset
- [ ] Firmware behavior after brownout
- [ ] Calibration data retention after firmware update

## 13. Master communication testing

- [ ] Basic module-to-master communication
- [ ] Full module brightness update rate
- [ ] Communication latency
- [ ] Packet integrity
- [ ] CRC/error detection
- [ ] Lost-packet behavior
- [ ] Corrupted-packet behavior
- [ ] Module disconnect behavior
- [ ] Module reconnect behavior
- [ ] Multiple modules operating simultaneously
- [ ] Status reporting from module to master
- [ ] Synchronization between module updates

## 14. Manufacturing verification

- [ ] Confirm every assembled part has a footprint
- [ ] Confirm every assembled part has an LCSC/JLCPCB part number
- [ ] Confirm every part is Basic or intentionally Extended
- [ ] Verify resistor and capacitor voltage ratings
- [ ] Verify capacitor dielectric and temperature rating
- [ ] Verify MOSFET package pinouts
- [ ] Verify op-amp package pinout
- [ ] Verify LED package pinout
- [ ] Verify solder-jumper footprints
- [ ] Verify test-point footprints
- [ ] Verify optional parts are marked DNP where appropriate
- [ ] Generate and inspect BOM
- [ ] Generate and inspect pick-and-place file
- [ ] Review PCB assembly orientation
- [ ] Inspect solder joints
- [ ] Inspect for tombstoned passives
- [ ] Inspect exposed pads and thermal soldering
