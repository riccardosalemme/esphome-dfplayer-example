# ESPHome + DFPlayer Mini Example

## Summary

- Control an old HiFi system faking is remote controller
- Play some sounds based on Home Assistant Automations


## Schematic

![ESPHome Dfplyaer Schematic](./img/esphome-dfplayer-schematic.png)


## How to dump your remote codes

Simply add in your ESPHome device configuration the following code. You will find every remote button code in the device logs. Then you can copy-and-paste in the IR Transmitter section.

> **You can find a more detailed guide [here](https://community.home-assistant.io/t/faking-an-ir-remote-control-using-esphome/369071) or in the [docs](https://esphome.io/components/remote_receiver/).**

```yaml
remote_receiver:
  pin: GPIO04 # D2
  dump: all
```

## ESPHome Configuration

### IR Transmitter

```yaml
remote_transmitter:
  pin: GPIO05 # D1
  carrier_duty_percent: 50%

- platform: template
    name: "Action Name"
    on_press:
      - remote_transmitter.transmit_pronto:
          data: "0000 006D 0022 0000 00B4 00A7 001B 0011 001B 0010 001B 003B 001B 003B 001B 0011 001B 003B 001B 0010 001B 0011 001B 0010 001B 0011 001B 003B 001B 003B 001B 0010 001B 003B 001B 0011 001B 0010 001B 003B 001B 003B 001B 003B 001B 0011 001B 003B 001B 0010 001B 0011 001B 0010 001B 0011 001B 0010 001B 0011 001B 003B 001B 0010 001B 003B 001B 003B 001B 003B 001B 0180 0000 006D 0003 0000 00B4 00A7 001B 003B 001B 0180"
```

> You have to create as many `platform: template` as the number of your remote buttons you've dumped in the previous step.

### DFPlayer Mini

> **It's extremelly important that every audio track you want to play is located in the mp3 folder in the root of your SDcard**. You can find more information in [this section of the documentation](https://esphome.io/components/dfplayer/#dfplayerplay_mp3-action).

> More button controls are exmplained in the [docs](https://esphome.io/components/dfplayer/).

```yaml
uart:
  tx_pin: GPIO13 # D7
  rx_pin: GPIO15 # D8
  baud_rate: 9600

button:
  - platform: template
    name: "Play Audio"
    id: play
    icon: "mdi:play"
    on_press:
      - dfplayer.play_mp3:
          file: 1
  - platform: template
    name: "Stop Audio"
    id: stop
    icon: "mdi:stop"
    on_press:
      - dfplayer.stop

dfplayer:
```


```yaml
number:
    # Volume slider
  - platform: template
    name: "Volume"
    id: "volume-slider"
    step: 1
    min_value: 0
    max_value: 30
    mode: slider
    icon: "mdi:volume-high"
    optimistic: true
    restore_value: true
    on_value:
      then:
        - dfplayer.set_volume: !lambda 'return x;'

    # Track selector
  - platform: template
    name: "Track Number"
    id: "track-number"
    step: 1
    min_value: 1 # first track
    max_value: 3 # last track
    mode: slider
    icon: "mdi:play"
    optimistic: true
    restore_value: true
    on_value:
      then:
        - dfplayer.play_mp3: !lambda 'return x;'
```

