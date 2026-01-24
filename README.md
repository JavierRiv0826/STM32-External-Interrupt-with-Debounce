# ⚡️STM32 External Interrupt with Debounce (PB0 → PC13)

📌 Description

This project demonstrates how to configure and use an external interrupt (EXTI) on an STM32 microcontroller using STM32CubeIDE and HAL.

A push button connected to PB0 triggers an interrupt, and an LED connected to PC13 is toggled.
A software debounce mechanism is implemented to prevent false triggers caused by mechanical button bouncing.

---

## 🚀 Features
- ✔ Based on **STM32F103C6 (Blue Pill)**
- ✔ External interrupt using EXTI line 0
- ✔ Button input on PB0
- ✔ LED output on PC13
- ✔ **Non-blocking software debounce**
- ✔ HAL-based implementation (CubeMX compatible)

---

## 🧩 Hardware Overview

### **Microcontroller**
- STM32F103C6
- ARM Cortex-M3 @ 72 MHz  
- 64 KB Flash, 20 KB RAM  

### **Clock Configuration**
- HSE: 8 MHz external crystal  
- SYSCLK: 72 MHz  
- AHB: 72 MHz  
- APB1: 36 MHz  
- APB2: 72 MHz  
---

## 🛠 Development Tools
- **STM32CubeIDE**
- **STM32CubeMX**
- **Git & GitHub**
- **Proteus / Hardware testing**

---

## 📂 Project Structure
/Core
/Inc → Header files
/Src → Main application source files
/Drivers → HAL drivers provided by STM32CubeMX
STM32F103C6.ioc → CubeMX project file
README.md → Project description

---

## 🔧 How to Use

### 1. Clone the Repository
```bash
git clone https://github.com/JavierRiv0826/STM32-External-Interrupt-with-Debounce.git
```

### 2. Open in STM32CubeIDE
- File → Open Projects from File System  
- Select the project folder

### 3. Build the Project
Press **Ctrl + B**  
or  
Project → Build Project

### 4. Flash the Microcontroller
- Connect ST-Link or USB-to-Serial (bootloader mode)
- Press **Debug** or **Run*
  
---

## 🧪 Proteus Simulation
A full Proteus simulation is included in the `/Proteus` folder.  
Open `test.pdsprj` in Proteus 8.6 or newer to test the STM32F103C6 external interrupt.


## 👤 Author
**Javier Rivera**  
GitHub: *JavierRiv0826*

