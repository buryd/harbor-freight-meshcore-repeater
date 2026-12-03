# Option B wiring

How [Option-B-DFR0559-wiring.png](Option-B-DFR0559-wiring.png) is connected. Parts are in [BOM-1W.md](BOM-1W.md). This build removes the Bunker Hill light’s lamp and its charge board. The light’s one solar panel and its 3.7 V, 1200 mAh cell stay. A DFRobot DFR0559 charges that cell. **USB OUT** feeds a RAK WisMesh 1W stack: a WisBlock base, a RAK3401, and a RAK13302.

[BUILD.md](BUILD.md) describes the other path, which keeps the factory charger and solders the cell to the XIAO. Once the DFR0559 is installed, the factory charger must not remain connected to the panel or the cell.

The module in the center of the drawing is a photograph of the real DFR0559 V1.1.

## Remove the factory charger

Take every panel lead and battery lead off the old board. Remove the LED and the motion sensor. The old board does not stay wired to the panel or the cell.

## Power

The panel’s positive lead lands on the left **SOLAR IN** screw. The negative lead lands on the right screw. That input is for a 5–6 V panel. Measure this panel alone in full sun before connecting it. The open-circuit voltage has to stay under 6.5 V, or the charger can be damaged.

The cell unplugs from the light. The white socket on the DFR0559 is a JST PH2.0, and it is the same connection as the green **BAT IN** screws. The cell’s plug can go into that socket only when it is a PH2.0 and it seats fully. Positive has to match the top **BAT IN** screw, and negative the bottom screw. Measure that before connecting a live cell. Harbor Freight has used more than one board in this light, so the wire order on the light’s socket is not a guide for the DFR0559.

If the plug does not seat fully, it is a different connector. Put the leads on the green screws instead: positive on the top screw, negative on the bottom screw. Use the white socket or the screws, not both.

In sun, the board charges the cell. Day or night, **USB OUT** — the USB-A socket on the right — stays at 5 V. That 5 V goes to the plug on the bottom of the RAK13302. Use label code **002**, the external-5 V version. Match positive and negative on that plug before power is applied. The cell stays on the DFR0559. The WisBlock battery plug stays empty.

## Ports to leave alone

The micro-USB on the top edge is **USB IN**. It is a charge input. Leave it empty. While it is plugged in, the board disconnects the solar panel.

The blue jumper only turns the red 5 V pins on and off. This build does not use those pins, and the jumper cannot switch **USB OUT**. The board has no always-on slide switch.

After the cell is connected, press **BOOT** once. Until that button is pressed, or until the panel starts charging, the battery protector holds **USB OUT** off.

## Radio

Flash **RAK WisMesh 1W Booster (3401 + 13302)** as a repeater from a computer before connecting it to the solar board. **USB OUT** is power only. Use the USA preset and keep the output near 24 dBm. A 22 dBm setting on this board’s SX1262 is about 1 W at the antenna jack, above the US grant of about 24.6 dBm.

The LoRa jack is the IPEX connector on the RAK13302. A short pigtail runs from that jack to an SMA bulkhead in the housing wall, then to the 915 MHz fiberglass antenna outside. Screw the antenna on before the radio has any power, including while it is being flashed.
