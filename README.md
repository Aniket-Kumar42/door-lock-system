# 🔐 Arduino Password-Based Door Lock System

A simple, password-protected door locking mechanism built using an **Arduino Uno** and a **12V DC solenoid lock**. Designed as an ideal entry-level electronics project for students, makers, and hobbyists.

---

## 📖 Project Overview

This project allows users to control a solenoid-based door lock by entering a pre-defined numeric password on a 4x4 matrix keypad. When the correct passcode is entered, the Arduino triggers a relay module to power and unlock the solenoid.

### ✨ Key Features
* **Password Protection:** Unlocks only when the correct pre-defined code is entered.
* **Customizable Passcode:** Easily change the password and code length directly in the Arduino sketch.
* **Beginner-Friendly:** Uses standard, accessible components and minimal wiring.

---

## 🛠️ Hardware Requirements

| Component | Quantity | Notes |
| :--- | :---: | :--- |
| **Arduino Uno** | 1 | Development board |
| **4x4 Matrix Keypad** | 1 | Shield or module |
| **12V DC Solenoid Lock** | 1 | Locking mechanism |
| **4-Channel Relay Module** | 1 | Controls power to the solenoid |
| **12V External Power Source** | 1 | 12V battery or DC adapter for the solenoid |
| **Jumper Wires** | As needed | Male-to-Male / Male-to-Female |

---

## 💻 Software Requirements

* **[Arduino IDE](https://www.arduino.cc/en/software)** — For writing, configuring, and uploading the code.
* **Keypad Library** — Available directly via the Arduino IDE Library Manager (*Sketch > Include Library > Manage Libraries... > Search for "Keypad"*).

---

## 🚀 Setup & Usage

### 1. Wiring
* Connect the **4x4 keypad** pins to the Arduino Uno digital pins (typically **pins 13 through 6**).
* Connect the **relay module** signal pin to the designated output pin on the Arduino.
* Wire the **12V DC solenoid lock** and **12V external power supply** through the relay's Normally Open (NO) and Common (COM) terminals so the relay safely switches the solenoid's power.

> **⚠️ Safety Note:** Always double-check your 12V power connections before powering on the circuit to avoid damaging the Arduino Uno.

### 2. Configuration
1. Open the provided `.ino` sketch in the **Arduino IDE**.
2. Locate the password variables near the top of the code.
3. Modify the **password** and **password length** to your preferred combination.

### 3. Uploading the Code
1. Connect your Arduino Uno to your computer via USB.
2. Go to **Tools > Board** and select **Arduino Uno**.
3. Go to **Tools > Port** and select the active COM/serial port.
4. Click the **Upload** button (`→`).

### 4. Operation
1. Power the Arduino and connect the 12V external power supply for the solenoid.
2. Enter your configured password on the 4x4 keypad.
3. Upon entering the correct code, the relay will activate and unlock the solenoid.

---

## 📚 References & Acknowledgments

* **Original Tutorial:** Harsh Sharma Technicals
* **Keypad Library Documentation:** [Arduino Playground - Keypad Library](https://playground.arduino.cc/Code/Keypad/)