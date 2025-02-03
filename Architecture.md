# Data flows
Loadcell/Strain gauge -> ADC -> MCU -> Data: Current weight or a vector with weights all with corresponding timestamp over Bluetooth/Wifi -> App or Website hosted on MCU. 

2025-01-27: Loadcell/Strain gauge -> ADC(Wheatstone bridge, currently HX711) <-> MCU (BLE GATT Server setup, ADC control (start-up and shut-down), Tx: Timestamp/Loadcell-data/Handshakes, Rx: Parameters: filtering/Minimum value/Reset) -> BLE GATT UART Service <-> BLE GATT UART Client + Web Bluetooth (PC, Phone, Any BLE compliant device + Web Bluetooth support such as Google Chrome)) <-> Webserver/Webpage Hosting the UI and interface to the system (Can be hosted anywhere just need to protect project sensitive code)

## Filtering
ADC/MCU reads values from the loadcell with at least 100 SPS(to be revised). Don't know yet if some filtering shall be done on the MCU. Current implementation on the RPie solution is looking on 3 values and will sort the current value out if the diff is to great to be possible. **Research needs to be done to find what the max RFD(Rate of force development) people have and leave in some more room. ** Filtering of unlikely values could be done on the MCU and then average filtering could be done on the receiver end unless the means high amount of data and power draw compare to doing the filtering on the MCU.
Reason for MCU filtering: 
* Sends less data to the receiver - Potentially less power draw?
* Less compute on the app/website

Reason for receiver filtering:
* Makes updates easier if there needs to be any adjustments to the filtering. As its only to the app and not to the MCU. (Though if the MCU is hosting the webserver and website it still needs to be updated...)

NEW proposal is to make the values configurable from the website/app. No need to update the MCU if the filtering is wrong. Just set new parameter values for the filter. 

## APP/Website
Need to talk to someone that have experience with android and website setups.
The reason to have both Wi-Fi and Bluetooth is to make the Smart scale available to all kinds of users. Both in the phone but also on PC. Websites is easier to go to than a app. Alternative to a webpage would to be running a .exe on the PC. But that would create its own problems. 
Idea was to create a simple app that connects to the device via Bluetooth to make that part seamless and then the app just runs a website directly from the MCU, idk if that's possible(Seems its not). Option is to be able to have both webserver and website on the MCU, and being able to toggle Bluetooth for phone connection and to Wi-Fi to connect via IP.  Via Bluetooth data is sent to the APP and everything is shown and done in the APP. Via Wi-fi the website is hosted on the MCU and then updated via WebSocket(most stable from previous testing compared to http request). 

### BLE - Promising
To investigate more is Web-Bluetooth over BLE. Its possible to use BLE with GATT and host a webpage(like on GitHub) and connect to a device with a custom GATT service. The sender/MCU will act as a server and a PC or Mobile will act as a Client requesting data from the Server. 
Android have a min 7,5ms delay over BLE, IOS have a min 20ms. 
From Wiki: "The bit rate is 1 Mbit/s (with an option of 2 Mbit/s in Bluetooth 5), and the maximum transmit power is 10 mW (100 mW in Bluetooth 5)."
-> 1/0,02 = 50 SPS -> 1 Mbit/s / 50 SPS -> 20 000 bit per Sample. 

Did some tests using a temperature BLE service as a server on the PICO 2w. Works as intended but during testing it doesn't work to adapt to weight service. But as i want to send custom data i shall set it up as UART instead, that way i can send data back and fourth. Just need to add a custom reader in JS to handle those packages.   



# Resources
## App
* https://docs.flutter.dev/get-started/install/windows/mobile
* https://urish.medium.com/start-building-with-web-bluetooth-and-progressive-web-apps-6534835959a6

* https://github.com/Wave1art/ESP32-Web-Bluetooth

## BLE
* https://docs.micropython.org/en/latest/library/bluetooth.html
* https://github.com/micropython/micropython/blob/master/examples/bluetooth/ble_uart_peripheral.py
* https://picockpit.com/raspberry-pi/everything-about-bluetooth-on-the-raspberry-pi-pico-w/
* https://github.com/WebBluetoothCG/web-bluetooth
* https://github.com/ferrygun/raspberry-pico-webbluetooth/tree/main
* https://github.com/sputnikdev/bluetooth-gatt-parser/blob/master/src/main/resources/gatt/characteristic/org.bluetooth.characteristic.gap.appearance.xml
* https://electrocredible.com/raspberry-pi-pico-w-bluetooth-ble-micropython/
* https://googlechrome.github.io/samples/web-bluetooth/index.html
* https://webbluetoothcg.github.io/web-bluetooth/#introduction
* https://djajafer.medium.com/building-a-web-bluetooth-serial-monitor-for-raspberry-pico-wireless-24fa62735293
* https://jimmywongiot.com/2019/08/13/advertising-payload-format-on-ble/
* https://github.com/charliegerard/myo-web-bluetooth.js