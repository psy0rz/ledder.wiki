### Advanced via Ledstream

If you want to control many ws2812 leds in realtime, the WLED DRGB protocol isnt powerful enough. Also WLED doesnt support updating multiple WS2812 ledstrips in parallel, and its sentitive to network jittering.

Ledstream is specially made to connect to ledder and stream via http. It cant do any of the things WLED can, and its more complicated to get running, but its highly recommended for many leds or HUB75 support:

Read this: https://github.com/psy0rz/ledstream/blob/main/README.md

Then come back for the configuration.

Also ledstream can store an animation to flash and play it in a loop.

## ledder configuration

Create a displayconf.js like this:
```
import OffsetMapper from "./ledder/server/drivers/OffsetMapper.js"
import {DisplayQOIShttp} from "./ledder/server/drivers/DisplayQOIShttp.js";
export let displayList = []

let mapper = new OffsetMapper(64, 32, true)
displayList.push(new DisplayQOIShttp(mapper, "983DAEEDA39C" ))
```

Make sure the width and height correspond with how you configured ledstream.

The ID should be the mac adress of your esp32. You can find it in the log output of ledder when it tries to connect.


