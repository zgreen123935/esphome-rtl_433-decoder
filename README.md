# RTL_433 Decoder Component for ESPHome
This ESPHome external component provides [rtl_433](https://github.com/merbanan/rtl_433) decoders for ESPHome [remote_receivers](https://esphome.io/components/remote_receiver.html).

## Basic how-to:
1.  Include what is needed for this external component via [packages](https://esphome.io/components/packages.html) directive in your esphome yaml config:
    ```yaml
    packages: 
        rtl_433: github://juanboro/esphome-rtl_433-decoder/rtl_433.yaml
    ```
2.  Add the rtl_433 config to your yaml with a remote_reciver id and an on_json_message handler...
    ```yaml
    rtl_433:
        id: my_rtl433_id
        receiver_id: rf_receiver
        on_json_message: 
            then:
                ....
    ```
    You can find example ESPHome json message trigger handling examples in the ESPhome MQTT [documentation](https://esphome.io/components/mqtt.html#on-json-message-trigger).  Examples are also included here.

3.  (optional) Alternatively to setting receier_id, you can send raw OOK/FSK pulse data to the decoder via lambdas like this:
    ```yaml
        - lambda: |-
            id(my_rtl433_id).recv_raw(rawdata);
    ```
## Working Examples
Two examples are provided:
1.  [esp32-rtl_433-decoder.yaml](https://github.com/juanboro/esphome-rtl_433-decoder/blob/main/examples/esp32-rtl_433-decoder.yaml) - MQTT relay - generates rtl_433 style MQTT messages from decoded receiver data.  Also includes example of how to generate Home Assistant API events.
1.  [esp32-rtl_433-sensors.yaml)](https://github.com/juanboro/esphome-rtl_433-decoder/blob/main/examples/esp32-rtl_433-sensors.yaml) - Example of creating specific ESPHome sensors from rtl_433 json messages.  It also shows how to limit to the component to only specific protocols, which will speed up processing and help prevent: Component remote_receiver took a long time for an operation (>30ms)

The example configurations points to a configuration with a ESP32 dev board connected to a TI-CC1101 board (both from AliExpress ~ $5 total).  However, any working way of receiving OOK on/off pulses or FSK mark/space data should be able to work.

## See Also...
Underlying library details: https://github.com/juanboro/rtl_433_Decoder_ESP


## LILYGO LoRa32 433 MHz + Blue Line PowerCost Monitor

Example: [examples/lilygo-lora32-433-blueline.yaml](examples/lilygo-lora32-433-blueline.yaml)

Target board: LILYGO T3 LoRa32 V1.6.x / V2.1_1.6, **433 MHz** version (SX1278/SX1276).
The on-board radio is used in OOK continuous receive mode; demodulated data comes out on
DIO2 (GPIO32), which `remote_receiver` reads and hands to the rtl_433 decoder.

| Function | GPIO |
| --- | --- |
| LoRa SPI SCK / MISO / MOSI | 5 / 19 / 27 |
| LoRa CS / RESET | 18 / 23 |
| LoRa DIO0 / DIO1 / DIO2 | 26 / 33 / 32 |
| OLED SDA / SCL | 21 / 22 |

### Build and flash

```bash
cd examples
cp secrets.example.yaml secrets.yaml   # fill in the church WiFi
pip install esphome
esphome run lilygo-lora32-433-blueline.yaml
```

Set `meter_kh` under `substitutions:` to the Kh printed on the meter face (for example 7.2 or 1.0).

### Blue Line decoder notes

- The Blue Line decoder (`blueline`, "BlueLine Innovations Power Cost Monitor", protocol 176 in
  upstream rtl_433) is in the vendored rtl_433 sources of `rtl_433_Decoder_ESP`, but the library's
  default device list leaves it out. The example compiles only this decoder with
  `-DMY_RTL433_DEVICES="DECL(blueline) "`.
- The decoder needs the sensor ID before it can decode power and energy messages. The component
  registers decoders with no argument, so the example re-registers the Blue Line decoder at boot
  with `auto` (or with the saved/configured ID).
- **Sensor ID:** leave `blueline_sensor_id: "auto"`. After flashing, briefly press the reset button on
  the meter sensor once. It announces its ID, and the ESP32 stores it in flash. If no ID announcement
  arrives, auto mode works the ID out from normal messages within a few minutes.
- **Never hold the sensor reset button after the ID is learned.** A brief press only re-announces the
  same ID, but holding it for more than about 10 seconds gives the sensor a new ID, and the saved ID
  stops matching. If that happens, press "Relearn sensor ID" in Home Assistant or the web UI.
- **Kh:** the decoder does not apply Kh. It reports `gap` (milliseconds between meter pulses) and
  `impulses` (running 16-bit pulse count). The example computes
  kW = Kh * 3600 / gap and cumulative kWh = pulses * Kh / 1000.
- **Batteries:** put fresh batteries in the meter sensor. The decoder reports `battery_ok` from the
  temperature/status message, exposed as "Sensor battery OK".
- Low loads: `gap` tops out at 65533 ms, so with Kh 7.2 the lowest power it can show is about 0.4 kW.
  Use the energy counter for lower loads.
