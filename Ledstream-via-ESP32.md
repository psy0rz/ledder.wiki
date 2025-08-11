### Advanced via Ledstream

If you want to control many ws2812 leds in realtime, the DRGB protocol isnt powerful enough. Also WLED doesnt support updating multiple WS2812 ledstrips in parallel, and its sentitive to network jittering.

This is why we created [Ledsteam](https://github.com/psy0rz/ledstream) . 

The displayconf-example.js has examples on how to configure it. (Its the DisplayQOISudp driver)
