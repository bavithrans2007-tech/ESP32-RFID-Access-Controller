# 🔐 ESP32 RFID ACCESS CONTROLLER

**Repository:** ESP32-RFID-Access-Controller

*An ESP32-based RFID access control system using the MFRC522 reader, with a web-based dashboard for card scanning and access monitoring.*

<p align="center">
  <b>Secure Access. Smart Technology. Simple Control.</b>
</p>

---

## 📌 1. Project Overview

The **ESP32 RFID Access Controller** is an embedded systems project developed using the ESP32 microcontroller and MFRC522 RFID reader module.

The system reads RFID card UIDs and checks them against a predefined list of authorized cards. Based on the result, it indicates whether access is granted or denied using LEDs and a buzzer.

A web-based dashboard displays the current access status, card information and recent scanning logs.

This project demonstrates the integration of RFID technology, embedded systems and IoT-based web monitoring.

---

## 🎯 2. Objectives

- Develop an RFID-based access control system.
- Read RFID card UIDs using the MFRC522 module.
- Interface the RFID reader with ESP32.
- Identify authorized and unauthorized RFID cards.
- Indicate access status using LEDs and a buzzer.
- Display scanning information through a web dashboard.

---

## 🛠️ 3. Hardware Components

| S.No | Component | Purpose |
|:---:|---|---|
| 1 | ESP32 Development Board | Main controller |
| 2 | MFRC522 RFID Module | Reads RFID cards |
| 3 | RFID Card / Key Tag | Card identification |
| 4 | Green LED | Access granted indication |
| 5 | Red LED | Access denied indication |
| 6 | Buzzer | Audio indication |
| 7 | Jumper Wires | Circuit connections |
| 8 | USB Cable | Programming and power |

---

## 💻 4. Software Requirements

- Arduino IDE
- ESP32 Board Package
- MFRC522 RFID Library
- HTML
- CSS
- JavaScript
- Web Browser

---

## ⚙️ 5. Working Principle

1. The ESP32 initializes the MFRC522 RFID reader.
2. The RFID reader waits for an RFID card.
3. When a card is presented, the reader reads its UID.
4. The ESP32 receives and processes the card UID.
5. The UID is compared with the predefined authorized card list.
6. If the card is authorized, the green LED turns ON and access is granted.
7. If the card is unauthorized, the red LED turns ON and access is denied.
8. The buzzer provides an audio indication.
9. The web dashboard displays the access status, card details and recent scanning logs.
10. After 3 seconds, the system returns to READY status.

---

## 🔌 6. System Architecture

```text
                  RFID CARD
                      |
                      v
              MFRC522 RFID READER
                      |
                      v
                    ESP32
                      |
                      v
                READ CARD UID
                      |
                      v
             CHECK AUTHORIZED UID
                      |
               +------+------+
               |             |
               v             v
          AUTHORIZED     UNAUTHORIZED
               |             |
               v             v
        ACCESS GRANTED  ACCESS DENIED
               |             |
               v             v
           GREEN LED     RED LED
               |             |
               +------+------+
                      |
                      v
                    BUZZER
                      |
                      v
                WEB DASHBOARD
                      |
                      v
             STATUS AND SCAN LOGS
```

---

## 🔄 7. Working Flow

| Step | Operation |
|:---:|---|
| 1 | Scan the RFID card |
| 2 | MFRC522 reads the card UID |
| 3 | ESP32 receives the UID |
| 4 | Check the authorized card list |
| 5 | Indicate granted or denied status |
| 6 | Activate the corresponding LED and buzzer |
| 7 | Update the web dashboard |
| 8 | Display recent scanning logs |

---

## 📸 8. Project Demonstration


### 8.1 ESP32 and MFRC522 Connections

<img width="1280" height="960" alt="2" src="https://github.com/user-attachments/assets/64d69702-b084-4ac3-8530-fc959282227d" />


### 8.2 RFID Card Scanning

<img width="1280" height="960" alt="5" src="https://github.com/user-attachments/assets/bf35f5d1-7bb3-41a2-adfc-3b18c3fe8d90" />



---

## 🌐 9. Web Dashboard Features

- Displays current RFID access status.
- Shows scanned card information.
- Displays ACCESS GRANTED or ACCESS DENIED.
- Maintains the latest 10 scanning log entries.
- Automatically refreshes information every second.
- Supports Wi-Fi connection.
- Provides an ESP32 hotspot fallback when Wi-Fi connection fails.

---

## 🚀 10. Applications

- Smart door access systems
- Laboratory access management
- College attendance systems
- Office access monitoring
- Restricted-area access management

---

## 🔮 11. Future Enhancements

- Add a relay-controlled electronic door lock.
- Add an LCD or OLED display.
- Send access notifications.
- Store access records in a database.
- Add cloud-based monitoring.
- Develop a mobile-friendly dashboard.

---

## 👨‍💻 12. Technologies Used

`ESP32` | `RFID` | `MFRC522` | `Arduino IDE` | `Embedded C/C++` | `SPI` | `HTML` | `CSS` | `JavaScript` | `IoT`

---

## 📖 13. Learning Outcomes

- ESP32 programming
- RFID communication
- SPI interfacing
- Embedded system development
- Hardware and software integration
- Web-based monitoring
- IoT application development

---

## 📜 14. License

This project is licensed under the **MIT License**.

---

<p align="center">
  <b>Developed as an Embedded Systems / IoT Project</b>
  <br><br>
  ⭐ If you find this project interesting, consider giving this repository a star!
</p><img width="1280" height="960" alt="3" src="https://github.com/user-attachments/assets/ed466289-0bbb-454e-9016-44f1c886d083" />
