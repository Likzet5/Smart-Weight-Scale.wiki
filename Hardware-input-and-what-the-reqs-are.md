# Basic needs SOC/MCU:
## Must:
* Wifi
* Bluetooth
* Delay no more than 50-100ms (Subject to change). Want data to update as much in realtime as possible. Bluetooth seems to be no more than a max of 25-30ms which should be okay. Some jitter could be tolerated as that could be filtered in the displayed data. 
* Small formfactor for small packing
* Built in ADC to reduce cables and formfactor. -< Not possible as i need Wheatstone bridge sensor support. Usually MCU don't have that support. 
* Realtime clock for timestamps

## Maybes:
* Host webserver and webpage

# Basic needs on built-in ADC:
* Basic strain gauge interface
* Precision 50 gram. Based on a max load of 250kg. 
* Bit precision needs to be 250 000g / (bit precision) = 50g -> bit precision = 1 0011 1000 1000 bin -> **13 bits**. This allows for a 13bit ADC with 50 grams precision up to 409 550 grams. A 12 bit ADC allows up to up to 204 750 grams with the same 50 gram precision. Maybe 50g is not a requirement? 100g is enough to have. Lessens the data needed to be transmitted as well. 
* 100 SPS? (to be revised)

# Basic needs Strain gauge:
* 150-300 kg max load. Maybe offer different sizes? Max loads for different applications?
* As small formfactor as possible
* Ways to attach a cable, hook, bolt etc
* Possible to build housing around

# Candidates
## SOC
* The Nano ESP32 S2 - Seems to have some issues with analog reading at the same time Bluetooth or Wifi is running. 
* Raspberry PIE PICO 1 RP2040/ 2 RP2035 W - There is versions using the RP2035 in a much smaller formfactor that could be used. Need to research what options there is. 
* Arduino Nano variant? 12 bit ADC
* ESP32 12 bit ADC, Wifi, Bluetooth
* Raspberry PIE as development and testing on SBC(Too big formfactor)

## Strain gauge


