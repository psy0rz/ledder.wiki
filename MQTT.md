# Control via MQTT

You can control ledder via MQTT, by starting the `MQTT` animation (in the `Remote` category). This special animation is like a plugin to enable MQTT support: the animation you select via MQTT runs inside it.

**NOTE: Make sure you've started and configured the MQTT animation first.**

In the controls of the MQTT animation you can specify:

* **MQTT url**: the broker to connect to, for example `mqtt://localhost` or `mqtt://mqtt.hackerspace-drenthe.nl`. Use `mqtts://` for TLS, and add `:port` for a non-standard port.
* **MQTT topic**: the base topic it listens on. The default is `ledder`, which is used in all examples below.

The controls of the selected animation show up in the `Current animation` group.

Commands are handled one at a time, in the order they arrive. Status and errors (connecting, disconnected, an unknown animation or preset, invalid JSON, ...) are shown in red in the top left corner of the display, until the next command arrives. When the connection to the broker is lost, the current animation is stopped.

| Topic | Payload | What it does |
|---|---|---|
| `ledder/select` | `<animation>/<preset>` | Select and start an animation with one of its presets |
| `ledder/stop` | ignored | Stop the current animation |
| `ledder/get` | ignored | Publish all control values of the current animation under `ledder/state/...` |
| `ledder/set/<control path>` | control value as JSON | Change one control of the current animation |
| `ledder/text/<text id>` | text parameters as JSON | Show or replace a text on top of the animation |
| `ledder/text/<text id>` | empty | Remove the text with this id |
| `ledder/text` | empty | Remove all texts |

## Starting an animation

Use this topic: `ledder/select`

The payload is the path of the animation, followed by the name of the preset. Use `default` for the default preset of an animation.

Example:

```console
mosquitto_pub -h mqtt.hackerspace-drenthe.nl -t 'ledder/select' -m 'Text/Marquee/default'
```

An unknown animation or preset shows `Animation not found: ...` or `Preset not found: ...` on the display.

## Stopping the animation

Use this topic: `ledder/stop`

Example:
```console
mosquitto_pub -h mqtt.hackerspace-drenthe.nl -t 'ledder/stop' -m ''
```

## Getting controls for selected animation

Use this topic: `ledder/get`

Each control is published as a separate message under `ledder/state/<control path>`. Controls in a group get the name of the group in their path.

Example:
```console
mosquitto_pub -h mqtt.hackerspace-drenthe.nl -t 'ledder/get' -m ''
```

MQTT output:
```
ledder/get (null)
ledder/state/Font {"selected":"C64"}
ledder/state/Font height {"value":0}
ledder/state/Font width {"value":0}
ledder/state/Text {"text":"Marquee  "}
ledder/state/Text color {"r":33,"g":255,"b":0,"a":1}
ledder/state/Stars/Enabled {"enabled":false}
ledder/state/Star field/Enabled {"enabled":false}
ledder/state/The Matrix/Enabled {"enabled":false}
ledder/state/Scrolling/Enabled {"enabled":true}
ledder/state/Scrolling/FPS {"value":60}
ledder/state/Scrolling/Rotate interval {"value":2}
ledder/state/Scrolling/Rotate interval randomizer {"value":0}
ledder/state/Scrolling/Rotate X step {"value":-1}
ledder/state/Scrolling/Rotate Y step {"value":0}
ledder/state/Scrolling/Circular {"enabled":false}
...
```

## Setting a control

Use this topic: `ledder/set/<control path>`

The control path is the same as in the output of `ledder/get`, and the payload is the value as JSON, in the same format `ledder/get` publishes it. For example:

* value or range: `{"value": 3}`
* text input: `{"text": "hello"}`
* switch or group: `{"enabled": true}`
* color: `{"r": 255, "g": 0, "b": 0, "a": 1}`
* select: `{"selected": "C64"}`

For example to change the text of the marquee animation:
```console
mosquitto_pub -h mqtt.hackerspace-drenthe.nl -t 'ledder/set/Text' -m '{"text":"hello"}'
```

## Showing texts

Use this topic: `ledder/text/<text id>`

This shows a text on top of the current animation. There can be many texts at once, each with its own id: sending a text with an existing id replaces it. The texts stay when another animation is selected or stopped.

The payload is JSON. Only `text` is required:

| Field | Description | Default |
|---|---|---|
| `text` | The text to show. `\n` starts a new line | |
| `x`, `y` | Anchor position | `0`, `0` |
| `font` | Name of the font: `Atari regular`, `C64 mono`, `C64`, `IBM bios`, `MSX`, `ZX Sierra Quest`, `Anarchist`, `Skid Row`, `Quasar`, `Computer`, `Picopixel`, `ORG v01`, `Tiny 3x3` or `Pixel-Gosub` | `C64` |
| `color` | `#rrggbb` or `r,g,b` | `#ffffff` |
| `scale` | Font scale | `1` |
| `wrapWidth` | Wrap lines that get wider than this | never wrap |
| `hAlign` | `left`, `centered` or `right`: how each line is placed relative to `x` | `left` |
| `vAlign` | `top`, `middle` or `bottom`: how the whole text is placed relative to `y` | `top` |
| `blinkOn` | Blink: show the text for this many seconds... | don't blink |
| `blinkOff` | ...then hide it for this many seconds | same as `blinkOn` |

Examples:
```console
mosquitto_pub -h mqtt.hackerspace-drenthe.nl -t 'ledder/text/clock' -m '{"text":"12:00","x":10,"y":4,"hAlign":"centered"}'
mosquitto_pub -h mqtt.hackerspace-drenthe.nl -t 'ledder/text/alert' -m '{"text":"ALERT","color":"#ff0000","blinkOn":0.5,"blinkOff":0.25}'
```

### Removing texts

An empty payload removes the text with that id:
```console
mosquitto_pub -h mqtt.hackerspace-drenthe.nl -t 'ledder/text/clock' -m ''
```

An empty payload to `ledder/text` itself, without an id, removes all texts:
```console
mosquitto_pub -h mqtt.hackerspace-drenthe.nl -t 'ledder/text' -m ''
```

## Node-RED

[doc/nodered/ledder-text-subflow.json](https://github.com/psy0rz/ledder/blob/main/doc/nodered/ledder-text-subflow.json) is a `Ledder text` subflow that builds the messages for showing texts.

Import it (Menu > Import), and connect its output to an `mqtt out` node for your broker. All text parameters are properties of the node, with dropdowns for the font and the alignments.

Input:

| Message | Description |
|---|---|
| `msg.payload` | The text to show. Empty removes the text with this id |
| `msg.remove = true` | Removes the text with this id |
| `msg.removeAll = true` | Removes all texts |
| `msg.<property>` | Overrides that property of the node, e.g. `msg.textId`, `msg.x` or `msg.color` |

Number properties use `0` for "not set": a wrap width of `0` doesn't wrap, and a blink off time of `0` is the same as the on time.
