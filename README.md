# Trilladora de Cartago - Coffee Roaster Monitor

![Project thumbnail](./assets/miniatura.jpg)

## Coffee Roasting Monitoring System

An economical, robust, and open-source solution designed for real-time temperature monitoring and roasting curves, created as a low-cost alternative to expensive commercial modules for the Cartago coffee mill.

### 🚀 Main Features
* **Dual Temperature Reading:** Simultaneous monitoring of the **Drum** and **Hopper** using high-precision thermocouples.
* **Local Display:** Integrated TFT screen to view process status, elapsed time, and the graphical evolution of temperature curves and RoR (Rate of Rise).
* **Industrial Control:** Control interface via an industrial switch (Normally Open) with debounce logic and stable readings adapted to noisy environments.
* **Compatibility:** Serial port data transmission for integration with roast logging software (such as Artisan).

### 🎥 System Operation & Video
You can watch the system operation and demonstration video inside the [`assets/`](./assets/test_roaster.mp4) folder.

### 🛠️ Hardware Used
* **Microcontroller:** Arduino Uno.
* **Temperature Sensors:** 2 x MAX6675 modules with thermocouples.
* **Display:** 1.8" TFT Screen (ST7735 driver with Hardware SPI).
* **Control Interface:** Industrial switch (Connected to pins A2 and GND with internal pull-up resistor).

### 🔮 Future Improvements
* **PCB Design:** Fabrication of a custom optimized printed circuit board using **KiCad**.
* **Migration to ESP32:** Replacing the Arduino Uno with an ESP32 to provide wireless connectivity and direct communication with **Artisan via TCP protocol**.

### 👨‍💻 Author
* **Juan Sebastián Valencia Londoño** 
* *AI-assisted code*
