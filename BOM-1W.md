# Harbor Freight MeshCore Repeater — 1 W bill of materials

One solar MeshCore repeater. The radio is a RAK WisMesh 1W stack. The lamp and the motion sensor come out of a Harbor Freight solar light. The light’s panel and its 3.7 V, 1200 mAh cell stay. A DFRobot DFR0559 charges that cell and feeds 5 V to the radio. Wiring is in [WIRING.md](WIRING.md). The earlier XIAO build is in [BOM.md](BOM.md).

Prices were read from the product pages on 3 December 2026, except the antenna and the wire, which were read on 18 November 2026. Prices exclude tax and shipping.

**Cash to buy one of each package: $78.56**

## Buy list

| Line | Buy | Used on this repeater | Item | Source | Part number | Price |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 kit | 1 kit | WisMesh High Power Booster Starter Kit, **915 MHz**, **External 5V** | [RAKwireless](https://store.rakwireless.com/products/meshtastic-1w-lora-booster-kit-rak3401) | RAK10724 | $39.00 |
| 2 | 1 | 1 | Solar Power Manager 5V, single-cell Li-ion, 5 V / 1 A output | [DFRobot](https://www.dfrobot.com/product-1712.html) | DFR0559 | $7.90 |
| 3 | 1 | 1 | Bunker Hill Security 115 Lumen Wall-Mount Solar Security Light, black | [Harbor Freight](https://www.harborfreight.com/115-lumen-wall-mount-solar-security-light-black-56252.html) | SKU 56252 | $14.99 |
| 4 | 1 pack of 2 | 1 antenna | Kaunosta 915 MHz LoRa antenna, 3 dBi, SMA male, with U.FL / MHF1 pigtail | [Amazon](https://www.amazon.com/dp/B0FDWFT1DH) | ASIN B0FDWFT1DH, model XF-A-7307 | $9.99 |
| 5 | 1 kit | A few inches of red and black | BNTECHGO 26 AWG silicone wire, 10 ft red and 10 ft black, 30-strand tinned copper | [Amazon](https://www.amazon.com/dp/B01CQJKC6E) | ASIN B01CQJKC6E, SW26G3008F10C2 | $6.68 |
| | | | | | **Package total** | **$78.56** |

Order the RAK kit as **915 MHz** and **External 5V Powered**. The battery-powered kit and the 868 MHz kit are different hardware. The label on the RAK13302 in the external-5 V kit is code **002**.

## What each line contributes

**1. Radio kit — $39.00.** Nordic nRF52840 on a RAK3401, Semtech SX1262 plus a SKY66122 amplifier on a RAK13302, both screwed to a RAK19007 base. The base is 30 × 60 mm. The hardware can reach about 30 dBm. The FCC grant for this module, FCC ID 2AF6B-13302, is about 24.5 dBm (280 mW). Flash **RAK WisMesh 1W Booster (3401 + 13302)** and keep the output near that grant. A 22 dBm setting on the SX1262 is about 1 W at the jack. USB on the base does not run the amplifier. The 5 V cable in this variant plugs into the bottom of the RAK13302, and the DFR0559 **USB OUT** feeds that cable. Match positive and negative before power is applied. Fit an antenna before the board has any power, including while it is flashed.

**2. Charge board — $7.90.** DFR0559 V1.1, 33 × 63 mm. One 4.5–6 V panel on **SOLAR IN** and one 3.7 V Li-ion cell on **BAT IN**. **USB OUT** is 5 V, up to 1 A, and it stays on. The panel’s open-circuit voltage has to stay under 6.5 V. Leave the micro-USB **USB IN** empty. Press **BOOT** once after the cell is connected.

**3. Solar light — $14.99.** The housing, one solar panel, and the 3.7 V, 1200 mAh Li-ion cell. Outside size is about 4.87 × 3.75 × 1.91 in. The LED lamp and the motion sensor are removed. Harbor Freight ships this SKU only inside the 48 contiguous states. The cell is a lithium-ion battery: recycle it, and follow the manual (do not open, crush, or heat it above 140°F). With no sun, this cell runs the repeater about 30 to 40 hours while it is listening.

**4. SMA antenna — $9.99 for two.** US-band antenna, 900–930 MHz, 3 dBi, 50 ohm, SMA male, about 7.7 in (19.5 cm). One repeater uses one antenna. The RAK kit already includes an IPEX-to-SMA cable, so the pigtail in this pack is a spare. The kit’s rubber LoRa antenna and its PCB antenna stay as spares. The fiberglass antenna is the one that mounts outside the housing.

**5. 26 AWG silicone wire — $6.68.** 20 ft total (10 ft red, 10 ft black). Silicone jacket, 30 × 0.08 mm tinned strands, about 1.5 mm outside diameter, rated 600 V, flexible from −60°C to 200°C. A few inches extend the panel leads and the cell leads to the DFR0559 screws. One repeater uses a few inches.

## Already in the box

| Comes with | Inside |
| --- | --- |
| RAK10724, external 5 V, 915 MHz | RAK19007 base ×1, RAK3401 ×1, RAK13302 ×1, 2.4 GHz BLE antenna ×1, LoRa PCB antenna ×1, USB cable ×1, IPEX-to-SMA cable ×1, SMA rubber LoRa antenna ×1, 5 V supply cable ×1, screws |
| DFR0559 | The charge board. No panel and no cell |
| Solar light, SKU 56252 | Enclosure, solar panel, 3.7 V 1200 mAh Li-ion cell, charge circuit, LED lamp, peel-and-stick mount |

The light’s charge circuit, LED, and motion sensor are not reused.

## Left over after one repeater

| Package | Left for the next build |
| --- | --- |
| Antenna 2-pack | 1 fiberglass antenna and 2 pigtails |
| RAK kit | BLE antenna, LoRa PCB antenna, SMA rubber antenna |
| 26 AWG wire | Most of the 20 ft |

A second repeater adds one RAK10724 external-5 V 915 MHz kit ($39.00), one DFR0559 ($7.90), and one solar light ($14.99). That is **$61.89**. The leftover antenna and wire cover that second radio.
