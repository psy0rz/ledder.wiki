# Ledder
![](https://github.com/psy0rz/ledder/raw/main/doc/2022-12-30_23-25.png)

LIVE DEMO: https://ledder.datux.nl/

# Examples and tutorials

 * [[Getting started]] Download and run ledder server.

## Displays and drivers

Currently recommended methods: Either use WLED or ledstream.

 * Easy: [[WLED via DRGB mode]] (up to 400 leds, uses more bandwidth)
 * Advanced: [[Ledstream via ESP32]] (up to 8channels x 256leds = 2048)
 * Advanced: [[Raspberry PI with WS2812 display]] (standalone, no bandwidth usage, up to 16channels x 256leds = 4096)
 * [[Pixelflut]] Usually used at hacker events and LAN parties.
 * [[IDM64x64 bluetooth display]] being sold at AliExpress.
 * [[Google Chromecast]] to stream the big-pixel animations to your TV
 * [[Hub75 Colorlight 5a-75b]] very experimental FPGA firmware (work in progress)
 * Other examples are in the [Default config](https://github.com/psy0rz/ledder/blob/main/displayconf-example.js). It has many complex led-layout examples.

<img width="974" alt="image" src="https://github.com/user-attachments/assets/9ee2360f-804b-4347-aad5-07fc43c55c9b" />

## Performance?

You would like that nodejs is too slow for this kind of thing, but it isn't: I'm running 12 ledstream displays of 64x32 pixels @60fps, and the node server process still uses only 10% CPU.

## Other stuff

* [[Development]] Create your own animations in nodejs.
* [[MQTT]] Control animations via mqtt


