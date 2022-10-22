- [Configuration Portal](#configuration-portal)
  * [Files Hierarchy](#files-hierarchy)
- [E-Ink Display](#e-ink-display)
  * [Files Hierarchy](#files-hierarchy-1)
  * [Learning Sources](#learning-sources)


This page is meant to help future developers build on this project, or just for curious folks who want to learn more about the architecture and decisions taken in the construction of this product
# Configuration Portal
## Israeli Bank Scraping
## Product Security
The final product is completely secured // TODO: explain

# E-Ink Display
In this section we will introduce some of the interesting coding decisions taken in the E-ink component

## Deep Sleep - RTC Data Memory
In order to achieve the goal of maximum power efficiency, we decided that the E-ink display should enter the state of `deepSleep` at every point in time when it can (for example, a set period of time after a button was pushed).
To avoid losing the data state after each deep sleep we used the RTC data section in the esp32; which is persistent between deep sleeps. The use of that data section enabled us to save the data that was queried from the RPI at the refresh time, and thus saving energy on unnecessary BLE communication.

## RPI communication with the E-ink
The communication is done using a BLE (Bluetooth Low Energy) connection. the connection is established at the setup function and the pairing between the two devices is persistent between deep sleeps and rests. 
At the initial paring of the two devices, a `passKey` is used as an authentication step. The `passKey` is displayed on the E-ink for the user to enter it in the configuration portal.
The data that is communicated between the RPI and the E-ink is based on Json format, and deserialized using the `ArduinoJson` library. 

## E-ink (LilyGo T5) IO setup
This is the diagram of the E-ink (LilyGo T5) IO setup based on [this](https://randomnerdtutorials.com/esp32-deep-sleep-arduino-ide-wake-up-sources/) article:

![image](https://user-images.githubusercontent.com/62950966/197338681-32919e9a-53ea-4563-b0c8-b6c9ccf637c0.png)

