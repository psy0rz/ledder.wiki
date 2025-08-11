# Pixelflut mode


## text mode flut protocol


It sent 125 FPS @118 MB/s with my laptop, only using 33%CPU. :)

```
import DisplayPixelflut from "./ledder/server/drivers/DisplayPixelflut.js";
let display=new DisplayPixelflut(128,32,'tickerpi.lan.nurd.space', 5004)
displayList.push(display)
```
## binary mode flut protocol

Binary mode pixel flooder, in UDP mode. 
https://github.com/JanKlopper/pixelvloed/blob/master/protocol.md

```
import DisplayPixelflutBinary from "./ledder/server/drivers/DisplayPixelflutBinary.js";
let display=new DisplayPixelflutBinary(128,32,'10.208.1.48', 5004)
displayList.push(display)
```

