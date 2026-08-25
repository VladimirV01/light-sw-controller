# Light Switch Controller Project
![PCB Render](images/light-sw-controller.png)
### Overview
This project is a custom-designed PCB intended to **replace the control board** in widely used **TUYA smart light switches**. It should support both **neutral** and **no-neutral** configurations, but I only have the version with neutral for tests. I read that the available current from the power supply on the n0-neutral versions might be smaller.

If you want to build one, before commiting please [**SEE OPEN ISSUES**](#open-issues).

There is an interactive BOM HTML file [here](bom/ibom.html), and a CSV BOM [here](production/bom.csv).
The [light-sw-controller.zip](production/light-sw-controller.zip) file can be used to order parts from JLCPCB (this is what I used). For other PCB manufacturers you might need to generate the production files yourself.

I have also added an example of **ESPHome code** I use for this device [here](esphome/light-sw.yaml). You absolutely do not need to complicate it as much as I did, you can go as simple as a sensor for the button and an output for the relay. I made it more complex because, apparently, I love to make my life harder...

---

### 🔧 Motivation

I designed this board for personal use, with several key enhancements in mind:

- **Integrated ESP32**: Enables full customization and smart home integration.
- **Bluetooth Proxy Functionality**: Extends the Bluetooth network and improves **room presence detection** using the ESP32.
- **Presence Sensing**: The board supports the addition of **mmWave presence sensors**, allowing for intelligent occupancy-based automation. (**Unfortunately this does not work, needs another revision with a shorter connector**)
- **Ease of access to Power Supply Module**: The board is connected to the power supply via a connector instead of direct soldering, offering accessibility in case you need to remove it and swap dead relays.


---

### 🌟 Key Features  

- ✅ **Form Factor Compatibility**  
  - Fits perfectly in the original TUYA switch case  
  - Fully compatible with the original **AC-DC power supply module**

- 🔁 **Tool-Free Replacement**  
  - Board can be swapped in and out **without any soldering or desoldering**
  - Ease of access to the power supply module in case you need to **swap a relay**

- 🔇 **Enhanced User Interaction**  
  - Uses **silent silicone tactile switches** for improved, noise-free tactile feedback

- 💡 **Independent Button LED Control**  
  - Each button has a **dedicated status LED**, controlled via **individual GPIO pins** for complete flexibility

- **Flexible buttons configuration**
  - The device supports configurations of **1, 2 or 3 buttons**.


---

### Open issues

- LD2410 Presence sensor does not get power due to bad contact inside the connector, so no presence sensing
- Footprint of the D1, D2 and D3 diodes, as well as RST and BOOT buttons have very small pads for hand soldering
