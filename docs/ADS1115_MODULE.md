# ADS1115 16-bit I²C ADC breakout module

**Document type:** Component / module reference  
**Status:** Reference documentation; the specific breakout has not been electrically characterized.  
**Source module:** Robu ADS1115 16-bit ADC, 4-channel, programmable-gain-amplifier breakout  
**Product page:** https://robu.in/product/ads1115-16-bit-adc-4-channel-programmable-gain-amplifier/  
**Primary silicon reference:** Texas Instruments ADS1113/ADS1114/ADS1115 datasheet (SBAS444), https://www.ti.com/lit/ds/symlink/ads1115.pdf

## Module and shipping specifications

The following physical and listing details are supplied for this breakout product. Shipping dimensions and weight describe the seller's shipping package, not the bare module.

| Parameter | Specification |
|---|---:|
| Model No. / Name | ADS1115 |
| Operating voltage | 2.0–5.5 V |
| PCB size (L × W) | 28 × 16 mm |
| Module weight | 2 g |
| Shipping weight | 0.005 kg (5 g) |
| Shipping dimensions | 9 × 8 × 5 cm |

*The 2.0–5.5 V operating range is consistent with the ADS1115 IC supply range. Confirm the exact breakout-board implementation and supply requirements before integration. The listed PCB dimensions are product-listing data and should be checked against the physical board before finalizing a footprint.*


![ADS1115 breakout pinout](../images/ads1115-module-pinout.svg)

*Figure 1. Module pinout redrawn from the supplied module photograph. The labels and order shown are for this breakout board, not the bare IC package.*

## 1. Overview

The ADS1115 is a 16-bit delta-sigma analog-to-digital converter (ADC) with an I²C interface, an input multiplexer, a programmable gain amplifier (PGA), and a programmable comparator. It supports up to 860 samples per second (SPS).

The ADS1115 can be configured for:
- Four single-ended input selections: AIN0, AIN1, AIN2 or AIN3, each measured relative to ground.
- Differential input selections through the internal multiplexer. The available pairings are AIN0–AIN1, AIN0–AIN3, AIN1–AIN3 and AIN2–AIN3.
- Six PGA full-scale settings, from ±0.256 V to ±6.144 V.
- Continuous-conversion or single-shot operation.
- Programmable data rate and comparator/ALERT behaviour.

The four analog inputs share one ADC core and are selected by the multiplexer. They are **not four simultaneous ADCs**. When several channels are read, the host must select and convert each channel in turn.

## 2. Module connector pinout

The supplied photograph shows a 10-pin header. The order below is top-to-bottom as displayed in that photograph.

| Position | Label | Function |
|---:|---|---|
| 1 | A3 | Analog input channel 3 |
| 2 | A2 | Analog input channel 2 |
| 3 | A1 | Analog input channel 1 |
| 4 | A0 | Analog input channel 0 |
| 5 | ALRT | Alert / conversion-ready output |
| 6 | ADDR | I²C slave-address selection |
| 7 | SDA | I²C serial data |
| 8 | SCL | I²C serial clock |
| 9 | GND | Ground |
| 10 | VDD | Module supply input |

**Important:** The board's header order is not the same as the ADS1115 IC package pin numbering. Use the breakout silkscreen and this module-specific table when wiring.

### 2.1 Analog inputs

- **A0–A3** are the four analog input pins.
- Single-ended measurements are referenced internally to GND.
- Differential measurements use two input pins as the positive and negative measurement nodes.
- Input voltages must remain within the IC's absolute input limits: approximately GND − 0.3 V to VDD + 0.3 V. Normal operating measurements should remain between GND and VDD.
- Do not apply a negative voltage to an analog input, or a voltage above the module supply, unless a suitable external protection/interface circuit is designed.

The PGA full-scale selection is **not** permission to apply a voltage above VDD. For example, selecting ±6.144 V while powering the module from 3.3 V does not make a 6.144 V input safe.

### 2.2 ALRT — Alert / Ready

The pin can be used as a comparator alert output or as a conversion-ready indication, depending on the configuration register. It is not required for basic polling-based measurements.

Check the breakout schematic or measure the board before assuming an onboard pull-up exists. If used with a microcontroller, ensure the pull-up voltage is compatible with that controller's GPIO.

### 2.3 ADDR — I²C address selection

The ADS1115 supports four I²C addresses. The address is selected by connecting ADDR to one of four permitted nodes:

| ADDR connection | 7-bit I²C address |
|---|---:|
| GND | 0x48 |
| VDD | 0x49 |
| SDA | 0x4A |
| SCL | 0x4B |

The address strap may be implemented by a resistor or solder bridge on a breakout. Verify the actual module implementation. Up to four ADS1115 devices can share one I²C bus if each has a unique address.

### 2.4 SDA and SCL

- **SDA:** bidirectional I²C data.
- **SCL:** I²C clock input.
- Both lines require pull-up resistors to the appropriate logic rail. Some breakout boards include pull-ups; their presence and value are not confirmed for this exact module.
- Do not connect pull-ups to 5 V when the controller GPIO is not 5 V tolerant.
- Keep the bus wiring short and use a common ground.

### 2.5 VDD and GND

The ADS1115 IC supply range is 2.0 V to 5.5 V. For direct connection to a 3.3 V ESP32 or Wemos-class controller, powering the module from **3.3 V** is the straightforward option, provided the breakout board supports it.

The module ground and controller ground must be connected. The module's supply range does not establish the voltage level of any onboard I²C pull-ups; inspect or measure the actual board.

## 3. Electrical and conversion characteristics

| Parameter | ADS1115 characteristic |
|---|---|
| Resolution | 16 bits |
| ADC architecture | Delta-sigma |
| Maximum data rate | 860 SPS |
| Analog input selections | Four single-ended or supported differential pairs |
| Programmable full-scale ranges | ±6.144, ±4.096, ±2.048, ±1.024, ±0.512, ±0.256 V |
| Supply voltage | 2.0 V to 5.5 V |
| Digital interface | I²C |
| I²C addresses | 0x48 to 0x4B |
| Operating modes | Single-shot and continuous conversion |

The full-scale range (FSR) controls the ADC's conversion scale. The nominal voltage represented by one code is:

\[
V_{LSB}=\frac{FSR}{32768}
\]

For a signed differential conversion, the output code is a signed 16-bit value. For a single-ended measurement, the useful output is non-negative when the input is within the normal 0-to-VDD range.

Example nominal code widths:

| PGA range | Nominal LSB |
|---:|---:|
| ±6.144 V | 187.5 µV |
| ±4.096 V | 125 µV |
| ±2.048 V | 62.5 µV |
| ±1.024 V | 31.25 µV |
| ±0.512 V | 15.625 µV |
| ±0.256 V | 7.8125 µV |

These are code-width calculations, not guaranteed system accuracy. Actual measurement performance also depends on ADC noise, offset/gain error, reference behaviour, source impedance, PCB layout, grounding, input filtering and calibration.

For single-ended conversion, the nominal voltage calculation is:

\[
V_{IN}=\text{Code}\times\frac{FSR}{32768}
\]

Use the FSR selected in the configuration register. Do not interpret a larger PGA range as permission to exceed VDD.

## 4. I²C connection to ESP32 / Wemos D1 mini

Example wiring for a 3.3 V controller:

| ADS1115 module | ESP32 | Wemos D1 mini (ESP8266) |
|---|---|---|
| VDD | 3V3 | 3V3 |
| GND | GND | GND |
| SDA | GPIO21 (common default) | D2 / GPIO4 (common default) |
| SCL | GPIO22 (common default) | D1 / GPIO5 (common default) |
| ADDR | GND for 0x48 | GND for 0x48 |
| ALRT | Optional GPIO input | Optional GPIO input |
| A0–A3 | Sensor outputs | Sensor outputs |

I²C pin assignments are configurable and board/core dependent. Confirm the pin mapping in the firmware for the exact controller board. The table gives common defaults, not a requirement of the ADS1115.

## 5. Example Arduino usage

Install the **Adafruit ADS1X15** library through the Arduino Library Manager. The following example reads A0 using the library's single-shot interface.

```cpp
#include <Wire.h>
#include <Adafruit_ADS1X15.h>

Adafruit_ADS1115 ads;

void setup() {
  Serial.begin(115200);
  Wire.begin();  // Use the board's configured SDA/SCL pins.

  if (!ads.begin(0x48)) {
    Serial.println("ADS1115 not found at 0x48");
    while (true) {
      delay(100);
    }
  }

  // ±4.096 V full-scale range.
  // This does not allow an input above VDD.
  ads.setGain(GAIN_ONE);
}

void loop() {
  int16_t raw = ads.readADC_SingleEnded(0);
  float voltage = ads.computeVolts(raw);

  Serial.print("A0 raw: ");
  Serial.print(raw);
  Serial.print("  voltage: ");
  Serial.print(voltage, 6);
  Serial.println(" V");

  delay(250);
}
```

The library's gain selection and voltage conversion helper should be used consistently. If the project uses another driver, verify that its gain constants and conversion scaling match the selected PGA range.

## 6. Input conditioning and protection

The breakout is an ADC module, not a complete sensor-interface front end. Add external conditioning where the sensor or installation requires it.

Recommended design checks:
1. **Voltage scaling:** Use a divider or amplifier where the sensor output can exceed the permitted input range. Include worst-case sensor output and fault conditions.
2. **Input protection:** Consider series resistance and suitable external clamps for signals that may exceed the rails. Ensure clamp current remains within component and ADC limits.
3. **RC filtering:** A small series resistor and capacitor to analog ground can reduce high-frequency noise. Select values based on sensor source impedance and required response time; do not choose values blindly.
4. **Source impedance:** High source impedance can increase settling errors and make channel-to-channel switching more sensitive. Buffer the signal if necessary.
5. **Grounding:** Use a defined analog return path. Avoid routing low-level sensor returns through high-current switching paths.
6. **Cable pickup:** Use short, shielded or twisted-pair wiring where appropriate, especially for high-impedance or low-level sensor signals.
7. **Power integrity:** Decouple the module supply close to the board and keep noisy digital/power wiring away from analog inputs.
8. **Calibration:** Calibrate the complete measurement chain using known input standards; ADC resolution alone does not establish measurement accuracy.

Never connect an unknown sensor output directly to A0–A3 before checking its voltage range, polarity, source impedance and fault behaviour.

## 7. Multi-channel operation

The ADS1115 has one conversion engine behind an input multiplexer. To read four sensors:
1. Select the desired input channel in the configuration register.
2. Start a conversion (or allow the continuous conversion to run).
3. Wait for conversion completion or poll the device.
4. Read the conversion register.
5. Select the next channel and repeat.

At 860 SPS, the theoretical aggregate conversion throughput is shared across selected channels; practical throughput is lower after I²C transactions, settling and firmware overhead. Do not treat 860 SPS as 860 samples per second per channel when scanning multiple inputs.

## 8. Breakout-specific items to verify before PCB integration

The product photograph and product listing do not establish every electrical or mechanical detail of the particular board revision. Before finalizing a PCB footprint or connecting it to a sensor circuit, verify:

- Exact module manufacturer/revision and IC marking.
- Header pin order against the actual silkscreen.
- Header pitch, row spacing, pin length and module outline.
- Mounting-hole diameter and centre coordinates, if used.
- ADDR strap implementation and default address.
- Presence, value and rail connection of SDA/SCL pull-up resistors.
- Presence and value of any ALERT/RDY pull-up.
- Any onboard regulator, level shifter, indicator LED or series resistor.
- Actual module supply current and behaviour over the intended supply range.

For the NC-HW-PHTDS-001 board, the breakout header is currently specified as 2.54 mm pitch. The exact breakout geometry and pin-row spacing must still be measured from the purchased module before the footprint is released.

## 9. References

1. Texas Instruments, **ADS1113 / ADS1114 / ADS1115 datasheet**, SBAS444: https://www.ti.com/lit/ds/symlink/ads1115.pdf
2. Texas Instruments, **A Basic Guide to I²C**, application report SBAA565, ADS1115 example: https://www.ti.com/lit/an/sbaa565/sbaa565.pdf
3. Robu.in, **ADS1115 16-bit ADC, 4-channel, programmable gain amplifier module**: https://robu.in/product/ads1115-16-bit-adc-4-channel-programmable-gain-amplifier/

---
**Engineering status:** Reference documentation only. The module has not been bench-tested as part of this documentation change. No accuracy, noise, footprint fit, ERC, DRC or manufacturing validation is claimed.
