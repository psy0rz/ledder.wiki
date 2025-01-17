** **THIS PAGE IS WORK IN PROGRESS** **

A raspberry PI can do up to 16 channels with up to 400 leds per channel. (recommended max 256 leds per channel)

## Install podman

To make things easier, we will install and manage ledder via podman.

```
apt install -y podman
```

## Install and run ledder

```
podman run -d --name ledder -p 3000:3000 --privileged --stop-signal SIGKILL -v ./displayconf.js:/app/displayconf.js docker.io/psy0rz/ledder
```

### Check output:

```
podman logs -f ledder

```

The first time you run the container it will compile the SMI led driver for your raspberry PI type, so this will take a couple of minutes.

You can stop/restart with podman stop ledder or podman restart ledder

### Auto start on boot

```
podman generate systemd -n ledder > /etc/systemd/system/ledder.service
systemctl daemon-reload
systemctl enable ledder
```
### Upgrade

To check and download the new container image version:

```
podman pull docker.io/psy0rz/ledder
```
If it downloaded a newer image, you will need to remove the container like this, and use the podman run command from above again.


```
podman rm ledder -f
```

## Config file


This is even more powerfull: Run ledder on a raspberry and connect up to 16 strips to the GPIO pins. (Uses DisplayRPI)

It depends on this module, install and test it first: [RPI-ws281x-smi](https://github.com/psy0rz/rpi-ws281x-smi)

NOTE: That module only works with a 32-bit OS! I'm using Rapsberry PI OS Lite 32-bit. (Debian bookworm/12)

Then, from the ledder directory run:
```console
npm i cmake-js
npm i ../rpi-ws281x-smi/
```

Use an example from displayconf-example.js to configure the DisplayRPI driver.

NOTE2: Since the pi probably doesnt have enough memory to build the vite-stuff, i usally run npm buildweb somewhere else and upload the result.

We really need a prebuilt docker image for this :)

