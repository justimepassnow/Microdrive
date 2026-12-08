# μDrive (Microdrive)

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Hardware License](https://img.shields.io/badge/Hardware_License-CERN--OHL--P--V2-blue)
[![OSHWA Certified](https://img.shields.io/badge/OSHWA-IN000092-green.svg)](https://certification.oshwa.org/in000092.html)

**μDrive** is an open-source hardware and software project designed to convert any standard "dumb" DC motor into a smart, closed-loop servo motor. By retrofitting a standard DC motor with an analog potentiometer or an I2C magnetic encoder, μDrive grants you precise control over position, velocity, and current.

---

## 💡 The Why, Who, and When

μDrive isn't meant to replace every hobby servo. Its goal is to get as much information and control out of each motor as possible — adding position, velocity, torque, and live feedback to every servo and running multiple servos in parallel.

### Why bother instead of using a normal servo?
* **Skip it if** you only need 1, 2, or a few servos to simply move to a given angle. Standard PWM hobby servos are simpler and all you need.
* **Use μDrive if** you are driving many servos and need **speed/velocity control**, **torque control**, and **real position feedback** instead of blind position commands.

### When to use it
* **Many servos & cleaner wiring:** Instead of running individual PWM signal wires to every motor, all μDrive boards share a single-wire UART bus.
* **Multi-dimensional control:** You need live telemetry (actual position, speed, current/torque) and parallel control across multiple axes.
* **Custom motors or drop-in upgrades:** You want smart-servo behavior on any brushed DC motor or inside an MG996-sized servo housing.

### Who is this for?
* **Robotics and animatronics builders** creating multi-joint mechanisms (arms, walkers, gimbals) where PWM wire clutter and lack of feedback hold the project back.
* **Makers and engineers** who want smart-servo capabilities (bus networking, PID tuning, closed-loop feedback) at a fraction of commercial smart-servo cost.

---

## ✨ Features

* **Universal DC Motor Support:** Works with standard DC brushed motors (within the limits of the onboard motor driver).
* **Closed-Loop Control:** PID-based control over Motor Position, Velocity, and Torque.
* **Single-Wire Communication:** Network multiple servos together using a half-duplex, single-wire UART interface.
* **Web-Based Dashboard:** Includes a Svelte-based WebGUI utilizing the Web Serial API. Connect a master microcontroller to your PC via USB, and monitor/tune your servo network directly from your browser.
* **High-Level API:** Control motors using high-level commands without worrying about register-level or bit-level operations.

---

## 📖 Documentation

A comprehensive documentation suite is available in the [docs](docs/) directory:
* **[Hardware Reference](docs/hardware.md):** Detailed specs of both board variants, pin mappings, and BOM.
* **[Firmware Guide](docs/firmware.md):** Protocol specifications, PID loop details, and compilation/flashing guide.
* **[Getting Started](docs/getting-started.md):** Step-by-step instructions from zero to a running servo network.
* **[MicroPython API Reference](docs/api-reference.md):** Comprehensive reference for the library, utility scripts, and wiring.

---

## 🛠️ Hardware Specifications

μDrive is available in **two PCB variants** sharing the same MCU and logic, but using different motor drivers:

| Feature | Servo Board | MG996 Drop-in Board |
|---|---|---|
| **Motor Driver** | CP2119 | MX512H *(also supports BDR6121H)* |
| **Form Factor** | Standard — attach to any DC motor | Drop-in replacement for MG996R servo |
| **Operating Voltage** | Up to 18V max | Up to 8.4V max *(7.5V max with BDR6121H)* |
| **Current Rating** | 5A continuous | 1.4A continuous / 3A peak |
| **PCB Files** | [servo_pcb](PCB/) | [servo_pcb_mg99x](PCB/) |

> [!NOTE]
> The MG996 Drop-in Board was updated from **BDR6121H** (7.5V max) to **MX512H** (up to 8.4V). Because of the pinout difference, a PCB routed for **MX512H** can use either **MX512H** or **BDR6121H**, but an older **BDR6121H** PCB cannot use **MX512H**.

### Board Layouts
<p align="center">
  <img src="docs/images/servo_pcb_front.jpg" alt="Servo Board Front" width="45%" />
  <img src="docs/images/servo_pcb_back.jpg" alt="Servo Board Back" width="45%" />
</p>

### Common Architecture (Both Boards)
* **Microcontroller:** MindMotion MM32G0001 (32-bit Cortex-M0, 48MHz, 16KB Flash, 2KB RAM)
* **Current Sensor:** INA180A2 (current sense amplifier) with a 0.01Ω shunt resistor for overcurrent protection
* **Power:** Onboard SL7533-3 3.3V logic regulator (supports input up to 24V)
* **Feedback Inputs:**
  * **Analog:** Standard potentiometer support (shared with the SDA pin).
  * **Digital (I2C):** 4-pad footprint (3.3V, SCL, SDA, GND) for external I2C magnetic encoders like the AS5600.
* **Communication:** Half-duplex, single-wire UART on PA12 (open-drain), 250000 baud, 8N1.

---

## 💻 Software & APIs

The project uses a Master/Slave architecture over a half-duplex UART bus. You simply import the driver library onto your master microcontroller and send high-level commands.

* **MicroPython:** A fully functioning driver library is currently available.
* **Arduino/C++:** *Coming soon!*

### WebGUI Architecture

```mermaid
graph TD
    Web["<span style='color:#000'>💻 Web Browser<br>(Svelte WebGUI)</span>"] -- "Web Serial API" --> Master["<span style='color:#000'>🧠 Master Microcontroller<br>(Running Python Script)</span>"]
    Master -- "Single-Wire UART" --> Servo["<span style='color:#000'>⚡ μDrive Servo Board</span>"]
    Servo --> Motor["<span style='color:#000'>⚙️ DC Motor + Encoder</span>"]

    %% Styling
    style Web fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    style Master fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px;
    style Servo fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    style Motor fill:#efebe9,stroke:#3e2723,stroke-width:2px;
```

<br>

### Web GUI

<p align="center">
  <img src="docs/images/webgui.jpg" alt="μDrive WebGUI Dashboard" width="80%" />
</p>

<br>

---

## 🚀 Getting Started

### 1. Flashing the Servo Board (via Picoprobe)

> *Why use a Raspberry Pi Pico?*
> Programming obscure chips like the MM32G0001 usually requires buying dedicated, expensive hardware programmers (like mm32link or ST-Link). By using a $4 Raspberry Pi Pico instead, we keep the project incredibly cheap and accessible. Even better: once you've flashed the servo board, you can wipe the Pico and reuse it as the master MicroPython controller for your entire servo network!

**Step 1: Turn the Pico into a Programmer**
Flash your Raspberry Pi Pico with the **Picoprobe** (Debug Probe) firmware to turn it into a CMSIS-DAP debugger. You can download the latest `debugprobe_on_pico.uf2` file directly from the [official Raspberry Pi GitHub Releases page](https://github.com/raspberrypi/debugprobe/releases). Just hold the BOOTSEL button, plug in the Pico, and drag-and-drop the file!

**Step 2: Wire the Pico to the μDrive Board**
Connect these 4 wires from the Pico to the programming header on the μDrive board:
* **Pico 3V3**  -->  **μDrive 3.3V**
* **Pico GND**  -->  **μDrive GND**
* **Pico GP2**  -->  **μDrive SWCLK** (Labeled **C** on the board)
* **Pico GP3**  -->  **μDrive SWDIO** (Labeled **D** on the board)

**Step 3: Install the Software Tools**
1. Install **VS Code** and add the **PlatformIO** extension.
2. Install **Python** on your PC.
3. Open a terminal and install the flashing tool by running: `pip install pyocd`
   * *(**Windows Users:** If `pyocd` fails to detect your probe later, Windows likely installed the wrong default driver. Download the free [Zadig tool](https://zadig.akeo.ie/), select "Picoprobe CMSIS-DAP" from the dropdown, and replace the driver with **WinUSB**).*

**Step 4: Open and Flash!**
1. Clone this repository and open the `Microdrive` folder in VS Code.
2. Click the PlatformIO **Upload** button (the small `→` arrow at the bottom of the screen). PlatformIO will automatically compile the code and trigger `pyocd` to flash it onto the MM32G0001!

### 2. Setting Up the Master MCU (Drivers)
Once the servo board is flashed, it listens for commands over a half-duplex UART line. You will need a "Master" microcontroller to send these commands.
* Currently, a **MicroPython** driver is provided. You can flash a standard Raspberry Pi Pico with MicroPython, import the provided driver library, and use simple high-level functions to command the servo.
* *(Arduino/C++ library support is coming soon!)*

### 3. Launching the Web GUI
To easily tune and monitor your servo network from your computer, you can run the provided Svelte WebGUI:
1. Ensure your Master MCU is connected to your PC via USB and running the serial bridge python script.
2. Open a terminal and navigate to the `gui` folder inside this repository.
3. Run `npm install` to download the web dependencies.
4. Run `npm run dev` to start the local server.
5. Open the provided `localhost` link in a browser that supports the Web Serial API (like Chrome or Edge) to connect to your Master MCU and start tuning!

---

## 🚧 Known Issues & Roadmap

Microdrive is actively under development. Current focus areas include:

* **🐛 EMI Stability:** The board occasionally stops responding to commands during massive current spikes. This is likely due to electromagnetic interference (EMI) crashing the MCU or bus. Hardware/software filtering improvements are being investigated.
* **🚀 Better I2C Encoder Support:** Writing the software drivers to fully utilize the AS5600 footprint.
* **⚙️ Control Optimization:** Improving the efficiency of the communication protocol and fine-tuning the torque and velocity control loops.
* **🔌 Arduino Compatibility:** Development of Arduino/C++ compatible driver libraries to control the servo network from Arduino-compatible microcontrollers.

---

## 🤝 Contributing

Contributions are welcome! Whether it's firmware, hardware, documentation, or the WebGUI — check out the [Contributing Guide](CONTRIBUTING.md) to get started. Found a bug or have an idea? [Open an issue](https://github.com/justimepassnow/Microdrive/issues).

---

## ⚖️ License

This project is fully open-source and [OSHWA certified](https://certification.oshwa.org/in000092.html) (**UID: IN000092**):
* The **Software/Firmware** is licensed under the [MIT License](LICENSE).
* The **Hardware (PCBs/Schematics)** is licensed under the [CERN-OHL-P v2](LICENSE-HARDWARE.txt).

You are free to build, modify, and integrate μDrive into your own projects (commercial or hobbyist).

