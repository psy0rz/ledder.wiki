### Advanced via Ledstream

Ledstream is specially made to connect to ledder and stream via http. It cant do any of the things WLED can, and its more complicated to get running, but its highly recommended for many leds or HUB75 support.

* Connects via http to ledder and uses compression.
* Low latency and no jitter.
* Supports ws2812 leds, up to 8channels x 256leds = 2048
* Supports HUB75 displays up to 64 x 64 pixels.
* Supports cheap Huidu WD-WF1 and Huidu WD-WF2 boards out of the box. (For HUB75 displays)
* Can store animations to flash and loop them when offline.

Go here and then come back: https://github.com/psy0rz/ledstream/blob/main/README.md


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


