# Using WLED 

You can just use the [WLED](https://kno.wled.ge/) project. (Ledder uses [DRGB mode](https://github.com/Aircoookie/WLED/wiki/UDP-Realtime-Control) )


## Configuration

Add this to displayconf.js:

import {DisplayWLED} from "./ledder/server/drivers/DisplayWLED.js"
displayList.push(new DisplayWLED(37,8, false, false, '10.0.0.209'))


In WLED you can configure the 2D matrix config to configure the display layout.