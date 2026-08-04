# Using WLED 

You can just use the [WLED](https://kno.wled.ge/) project. 

Ledder uses [DRGB mode](https://github.com/Aircoookie/WLED/wiki/UDP-Realtime-Control) 

First just make sure your leds works normally via WLED, and use some default WLED patterns to test them.

After that configure ledder to stream to it.


## Configuration

Add this to displayconf.js:

```
import {DisplayWLED} from "./ledder/server/drivers/DisplayWLED.js"
export let displayList = []
displayList.push(new DisplayWLED(37,8, false, false, '10.0.0.209'))
```

The two numbers are the width and height. The other parameters are for flipping, and the ip.

In WLED you can configure the 2D matrix config to configure the display layout.


## More performance?

If you want more leds, less bandwidth and less network jitter, use ledstream instead: https://github.com/psy0rz/ledder/wiki/Ledstream-via-ESP32

