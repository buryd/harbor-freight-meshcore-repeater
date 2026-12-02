# Option B wiring

How [Option-B-DFR0559-wiring.png](Option-B-DFR0559-wiring.png) is connected. This is the no-solder power path: the Bunker Hill light’s one solar panel and a single 3.7 V cell feed a DFRobot DFR0559, and that board powers the radio over USB. The construction steps in [BUILD.md](BUILD.md) solder the light’s cell to the XIAO instead. Use one of those power paths, not both.

The module in the center of the drawing is a photograph of the real DFR0559 V1.1.

## Power

The panel’s positive lead lands on the left **SOLAR IN** screw. The negative lead lands on the right screw. That input is for a 5–6 V panel. Measure this panel in full sun before connecting it. The open-circuit voltage has to stay under 6.5 V, or the charger can be damaged.

The cell’s positive lead lands on the top **BAT IN** screw. The negative lead lands on the bottom screw. The white JST plug beside that terminal is the same battery connection. Use the screw terminal or the JST, not both.

In sun, the board charges the cell. Day or night, **USB OUT** — the USB-A socket on the right — stays at 5 V. A USB-A to USB-C cable carries that power to the XIAO nRF52840, and the XIAO powers the Wio-SX1262.

## Ports to leave alone

The micro-USB on the top edge is **USB IN**. It is a charge input. Leave it empty. While it is plugged in, the board disconnects the solar panel.

The blue jumper only turns the red 5 V pins on and off. This build does not use those pins, and the jumper cannot switch **USB OUT**. The board has no always-on slide switch.

After the cell is connected, press **BOOT** once. Until that button is pressed, or until the panel starts charging, the battery protector holds **USB OUT** off.

## Radio

Flash and configure the XIAO from a computer before connecting it to the solar board. **USB OUT** is power only.

The LoRa jack is the U.FL connector on the Wio-SX1262. The chip antenna on the XIAO is Bluetooth. A short pigtail runs from the U.FL jack to an SMA bulkhead in the housing wall, then to the 915 MHz fiberglass antenna outside. Screw the antenna on before the radio has power.
