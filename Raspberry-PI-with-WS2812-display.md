
# Advanced via raspberry

This is even more powerful: Run ledder on a raspberry and connect up to 16 strips to the GPIO pins. (Uses DisplayRPI)

It depends on this module, install and test it first: [RPI-ws281x-smi](https://github.com/psy0rz/rpi-ws281x-smi)

NOTE: That module only works with a 32-bit OS! I'm using Raspberry PI OS Lite 32-bit. (Debian bookworm/12)

Recommended is a Raspberry PI 3 or higher, or a Pi Zero W 2.

# Installation

## 1. Flash Rapsberry PI OS Lite 32-bit. (Debian bookworm/12) on your SDcard.

Make sure to use a **32-bit** OS.

Use rpi-imager to make this easier: <https://www.raspberrypi.com/software/>

## 2. Disable audio drivers

Important, the audio drivers conflicts, so you will get glitches if its enabled.

To disable them, create a file /etc/modprobe.d/blacklist-ws281x.conf with:
```
blacklist snd_bcm2835
blacklist snd_pcm
blacklist snd_timer
blacklist snd_pcsp
blacklist snd
blacklist snd_soc_core
blacklist snd_pcm_dmaengine
blacklist snd_soc_hdmi_codec
blacklist snd_compress
blacklist vc4
```

And run:
```
update-initramfs -u
reboot
```

## 3. Install podman

To make things easier, we will install and manage ledder via podman.

```
apt install -y podman
```

## 4. Install and run ledder

NOTE: first create a displayconf.js, from the examples later on this page.

```
podman run -d --name ledder -p 3000:3000 --privileged -v ./displayconf.js:/app/displayconf.js docker.io/psy0rz/ledder
```

### Check output:

```
podman logs -f ledder

```

The first time you run the container it will compile the SMI led driver for your raspberry PI type, so this will take a couple of minutes.

You can stop/restart with podman stop ledder or podman restart ledder

## 5. Auto start on boot

```
podman generate systemd -n ledder > /etc/systemd/system/ledder.service
systemctl daemon-reload
systemctl enable ledder
```

## 6. Upgrade

To check and download the new container image version:

```
podman pull docker.io/psy0rz/ledder
```
If it downloaded a newer image, you will need to remove the container like this, and use the podman run command from above again.


```
podman rm ledder -f
```

## More info:

It uses this module for actual led control: [RPI-ws281x-smi](https://github.com/psy0rz/rpi-ws281x-smi)


# Configuration

There are many possible arrangement of leds, here are some examples

## Pinout

![](https://github.com/psy0rz/rpi-ws281x-smi/blob/main/rpi-smi-pins.png)

Usually it's easiest to have row 1 or display 1 on output SD0 etc. But it's possible to adjust the order in software. (the examples do this since I copied them from real projects)

## configuration: Volleybal net

8 ledstrings with 90 leds on volleyball net. It can be easily rolled up to take to hacker camps.

Ingredients:
 * Raspberry Pi Zero 2
 * Official volleybal net ( 10cm x 10cm grid size): https://sportnettenshop.nl/collections/online-volleybalnetten-bestellen-doe-je-hier-zeer-snelle-levering/products/volleybalnet-meest-eenvoudige-uitvoering
 * Led strings: https://nl.aliexpress.com/item/1005005551648167.html  (Choose transparent Big Led)
 * lots tierips :)
 * Power supply. (It draws 32 A at max current)

![image](https://github.com/user-attachments/assets/5ab1ba8e-be0b-4d0d-af6c-b982f8a94093)

![photo_6015022336098550508_y](https://github.com/user-attachments/assets/cf4434a4-1626-4e7f-85ec-732aaad85866)


The last parameter of the offsetmapper is the channel order. (normally row 1 should be at SD0 , etc)

The last parameter of DisplayRPI is the RGB order (change it to 0 if the colors are wrong)
```
import {DisplayRPI} from "./ledder/server/drivers/DisplayRPI.js"
import OffsetMapper from "./ledder/server/drivers/OffsetMapper.js"

export let displayList = []

let mapper = new OffsetMapper(90, 8, true, [0,1,2,3,4,5,6,7])
mapper.flipY()
displayList.push(new DisplayRPI(mapper,90,1))

```

## Configuration: circle marquee

<img width="947" alt="image" src="https://github.com/user-attachments/assets/35b26ad9-1d93-46cf-ab46-c9dffce8106a" />

Raspberry PI with 5 displays next to eachother in a loop, the displays are zigzag displays of 8x32 pixels (standard ali express ws2812 matrix stuff)

```
import {DisplayRPI} from "./ledder/server/drivers/DisplayRPI.js"
import OffsetMapper from "./ledder/server/drivers/OffsetMapper.js"

export let displayList = []

let mapper = new OffsetMapper(32*5, 8, false)
mapper.zigZagY()
mapper.flipY()
displayList.push(new DisplayRPI(mapper, 32*8))


```

## Configuration: 10 stacked 8*32 displays

<img width="745" alt="image" src="https://github.com/user-attachments/assets/26f0e116-590c-4e43-bc70-fcb4ff08fcb8" />

Raspberry PI with 10 portrait 8x32 displays next to eachother. Each channel has one display. To figure our the displayNr order, use Tests/TestGrid/alu10x


```
import {DisplayRPI} from "./ledder/server/drivers/DisplayRPI.js"
import OffsetMapper from "./ledder/server/drivers/OffsetMapper.js"


export let displayList = []

let matrixZigZag = new OffsetMapper(8, 32, true)
matrixZigZag.zigZagX()
matrixZigZag.flipX()
matrixZigZag.flipY()

let stackedMatrix = new OffsetMapper(8*10, 32, true)
stackedMatrix.addGrid(matrixZigZag, 0,0, 6)
stackedMatrix.addGrid(matrixZigZag, 1,0, 4)
stackedMatrix.addGrid(matrixZigZag, 2,0, 2)
stackedMatrix.addGrid(matrixZigZag, 3,0, 3)
stackedMatrix.addGrid(matrixZigZag, 4,0, 0)
stackedMatrix.addGrid(matrixZigZag, 5,0, 8)
stackedMatrix.addGrid(matrixZigZag, 6,0, 1)
stackedMatrix.addGrid(matrixZigZag, 7,0, 9)
stackedMatrix.addGrid(matrixZigZag, 8,0, 7)
stackedMatrix.addGrid(matrixZigZag, 9,0, 5)
displayList.push(new DisplayRPI(stackedMatrix, 8*32)) //1 display per channel (8*32)


```