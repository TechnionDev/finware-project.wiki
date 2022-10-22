- [Configuration Portal](#configuration-portal)
  * [Israeli Bank Scraping](#israeli-bank-scraping)
  * [Product Security](#product-security)
- [E-Ink Display](#e-ink-display)
  * [Deep Sleep - RTC Data Memory](#deep-sleep---rtc-data-memory)
  * [RPI communication with the E-ink](#rpi-communication-with-the-e-ink)
  * [E-ink (LilyGo T5 2.3) IO setup](#e-ink--lilygo-t5-23--io-setup)
- [Examples For Adding Features](#examples-for-adding-features)
    + [Rescan button](#rescan-button)
  * [Multiple E-Ink for One RPi](#multiple-e-ink-for-one-rpi)

This page is meant to help future developers build on this project, or just for curious folks who want to learn more about the architecture and decisions taken in the construction of this product
# Configuration Portal
## Israeli Bank Scraping
The RPI uses the [israeli-bank-scrapers](https://github.com/eshaham/israeli-bank-scrapers) open source project, in order to scrape the financial information of the user. 

## Product Security
The final product is completely secured.

This is achieved by implementing several technologies in each part of the project:
1. HTTPS Certificate for the Configuration portal
2. MITM protected Bluetooth pairing between the RPi and the display

3. All the data is stored locally on your own RPi


# E-Ink Display
In this section we will introduce some of the interesting coding decisions taken in the E-ink component

## Deep Sleep - RTC Data Memory
In order to achieve the goal of maximum power efficiency, we decided that the E-ink display should enter the state of `deepSleep` at every point in time when it can (for example, a set period of time after a button was pushed).
To avoid losing the data state after each deep sleep we used the RTC data section in the esp32; which is persistent between deep sleeps. The use of that data section enabled us to save the data that was queried from the RPI at the refresh time, and thus saving energy on unnecessary BLE communication.

## RPI communication with the E-ink
The communication is done using a BLE (Bluetooth Low Energy) connection. the connection is established at the setup function and the pairing between the two devices is persistent between deep sleeps and rests. 
At the initial paring of the two devices, a `passKey` is used as an authentication step. The `passKey` is displayed on the E-ink for the user to enter it in the configuration portal.
The data that is communicated between the RPI and the E-ink is based on Json format, and deserialized using the `ArduinoJson` library. 

## E-ink (LilyGo T5 2.3) IO setup
This is the diagram of the E-ink (LilyGo T5 2.3) IO setup based on [this](https://randomnerdtutorials.com/esp32-deep-sleep-arduino-ide-wake-up-sources/) article:

![image](https://user-images.githubusercontent.com/62950966/197338681-32919e9a-53ea-4563-b0c8-b6c9ccf637c0.png)
<img src="https://user-images.githubusercontent.com/62950966/197338681-32919e9a-53ea-4563-b0c8-b6c9ccf637c0.png" height="100" />

# Examples For Adding Features

### Rescan button

The absolute majority of the time the E-Ink is in deep sleep to preserve battery.

You can read about deep sleep to understand the mechanism better.

To add another button you'd need another RTC GPIO pin.

`void handleClick(int gpiopin)` is the function that handles button clicks. It is being called for handling both wakeup clicks and clicks when the E-Ink is running fully awake.

So in that function a new `else if` for the new button needs to be added. The `else if` would call the handler of that rescan action.

Lastly, to make sure that the new GPIO can also wake up the E-Ink, you'd need to add it to the mask for the deep sleep wakeup (`BUTTON_PIN_BITMASK`).

## Multiple E-Ink for One RPi

Another implemented feature, is that you can have as many displays as you want to spread around the house that will all work simultaneously, using only a single RaspberryPi.

This feature can be used to put multiple displays in different areas in the house.