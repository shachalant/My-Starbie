# My Starbie

![Starbie 3D render](images/starbie_3d_model.png)

A pocket-sized virtual pet that lives on your desk, watches your room's temperature and humidity, and reacts when you tilt, shake, or press its buttons. It works like a desktop Tamagotchi on a star-shaped PCB.

## Why I made this
I built this for week 1 of Hack Club's Half Life. I followed the beginner's guide to design my first PCB. Starbie puts a microcontroller, an OLED display, a motion sensor, and a temperature/humidity sensor on one custom board. My full build log is in [JOURNAL.md](JOURNAL.md).

## What it does
- **Virtual pet animations:** a 32×32 pixel-art pet I drew myself wanders around the 0.96" OLED and reacts to what you do.
- **Tilt-controlled radial menu:** press the menu switch, tilt the board toward **NAP**, **PLAY**, **FEED**, or **PET**, then press again to confirm. Each action has its own animation and changes the pet's stats.
- **Stats:** Joy, Energy, and Fullness (0–100). They're saved to flash, so your pet remembers them after a power cycle. The pet's face changes with how joyful it is.
- **Motion responses:** shaking Starbie (MPU6050) wakes it up and makes it a little grumpy (−5 joy).
- **Environment sensing:** the DHT11 reads room temperature and humidity. When you shake Starbie, it breaks into a sweat drop if the room is 24 °C or warmer, or shows a snowflake if it's 18 °C or colder.

## Pictures

| PCB – front | PCB – back |
| :---: | :---: |
| ![PCB front](images/pcb_front.png) | ![PCB back](images/pcb_back.png) |

**Schematic (KiCad):**

![Schematic](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/WyN6YOeG4UtFVFQxcC7rI7Awh9i5F6xj/247f05039c100c661f42a47adec0f73b004388c62f45a4676bb4ce8737e91e2a.png)

**3D model with all components placed:**

![3D model with components](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/WyN6YOeG4UtFVFQxcC7rI7Awh9i5F6xj/7302d0b42a9472cab8ad6dacb19b02c67128ba9cc5e16b148b187145b7d3fd50.png)

**The pet sprite** (drawn in Pixquare, converted with image2cpp):

![Pet sprite](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/WyN6YOeG4UtFVFQxcC7rI7Awh9i5F6xj/d05d4d170b30edc430f4be3b6b8f52f011e7ee4c2b25868d31ffb7847e21467b.png)

**Firmware running in the simulator** (sweat drop, snowflake, and joy expressions):

![Simulator](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/WyN6YOeG4UtFVFQxcC7rI7Awh9i5F6xj/9ab7c2a956ebe5e8f7b354d6b91c97e3234a5e534aeffa77593809b2e60d5216.png)

## Bill of materials

| Part | Purpose | Qty | Unit price | Link |
| :--- | :--- | :---: | ---: | :--- |
| Seeed Studio XIAO ESP32-C3 | Microcontroller with built-in BLE | 1 | $5.14 | [AliExpress](https://www.aliexpress.com/item/1005006828136326.html) |
| 0.96" SSD1306 OLED (I2C, 4-pin) | Pet display screen | 1 | $1.19 | [AliExpress](https://www.aliexpress.com/item/1005006141235306.html) |
| MPU6050 breakout (GY-521) | Motion and orientation sensing | 1 | $1.96 | [Amazon](https://a.co/d/0gVlRjZP) |
| DHT11 | Temperature and humidity sensing | 1 | $1.19 | [AliExpress](https://www.aliexpress.com/item/1005008818897051.html) |
| MX switches (30 pack, 2 used) | User input | 1 | $1.19 | [AliExpress](https://www.aliexpress.com/item/1005005908829758.html) |
| Keycaps (10 pack, 2 used) | Switch covers | 1 | $0.86 | [AliExpress](https://www.aliexpress.com/item/1005012619338874.html) |
| 10 kΩ resistor (through-hole) | Pull-up for the DHT11 data line | 1 | $0.79 | [AliExpress](https://www.aliexpress.com/item/1005011882613987.html) |
| Custom PCB (2-layer, 114.5 × 91.5 mm) | The star-shaped board | 1 | $16.85 | [JLCPCB](https://jlcpcb.com/) |
| | | | **$29.17** | |

The same list is in [BOM.csv](BOM.csv). You'll also need some 2.54 mm male pin headers (the OLED and MPU6050 usually come with them), solder, and a USB-C cable.

## Pinout
| XIAO pin | ESP32-C3 GPIO | Connected to |
| :--- | :--- | :--- |
| `D1` | GPIO3 | DHT11 DATA (pulled up to 3V3 by R1) |
| `D2` | GPIO4 | SW1, the menu button (to GND, internal pull-up) |
| `D3` | GPIO5 | SW2, the stats button (to GND, internal pull-up) |
| `D4` | GPIO6 | I2C **SCL** (OLED + MPU6050) |
| `D5` | GPIO7 | I2C **SDA** (OLED + MPU6050) |
| `3V3` | – | OLED, MPU6050, DHT11, R1 |
| `GND` | – | Ground pour (both layers) |

> **Note:** on this board, D4 is SCL and D5 is SDA, which is the reverse of the XIAO's default I2C pins. The firmware sets `Wire.begin(SDA = GPIO7, SCL = GPIO6)` to match.

## Assembly

![Component placement](images/assembly_placement.png)

Every part goes on the **front** (the side with the cat artwork). The "1" marks show pin 1 for each part, which is the square pad on the PCB. Solder the lowest parts first so the board sits flat while you work.

1. **Order the PCB.** Upload [`my_starbie_gerbers.zip`](my_starbie_gerbers.zip) to JLCPCB. The defaults work fine: 2 layers, 1.6 mm, HASL. Pick any solder mask color.
2. **R1 (10 kΩ resistor).** Bend the legs, insert it at the top point of the star, solder, and trim the leads. It can go in either direction.
3. **XIAO ESP32-C3 (U2).** The XIAO mounts flat on the board using its castellated edge pads, with the USB-C port facing the top edge. Line up all 14 edge pads with the footprint. Tack one corner pad first, check alignment, then solder the rest, adding a little extra solder so each joint wets up the side of the castellation. The pads under the XIAO (battery and JTAG) don't need solder.
4. **DHT11 (U1).** Insert it on the front with the grille facing out and pin 1 (VCC) on the square pad. Solder all four pins. The footprint is for the bare 4-pin DHT11. If yours is a 3-pin module, check its labels and match VCC / DATA / GND to pads 1, 2, and 4.
5. **OLED (J1).** Solder a 4-pin header to the board, then mount the OLED on top so the screen covers the middle of the star. The pin order is **GND, VCC, SCL, SDA**, with GND on the square pad. Check your module's silkscreen before soldering, because some OLEDs swap VCC and GND. The four large holes line up with the OLED's mounting holes if you want to use standoffs.
6. **MPU6050 (J2).** Solder the 8-pin header and mount the GY-521 breakout with **VCC on the square pad**. Only VCC, GND, SCL, and SDA are used. The other four pins (XDA, XCL, AD0, INT) are only there for mechanical support.
7. **MX switches (SW1, SW2).** Press each switch into the board until it clips flat, solder the two pins, and add the keycaps. SW1 (upper left) is the **menu** button and SW2 (lower left) is the **stats** button.
8. **Inspect.** Look for solder bridges, especially between the XIAO's pads. With a multimeter, check that 3V3 and GND aren't shorted before you plug in USB.

## Flashing the firmware
1. Install the [Arduino IDE](https://www.arduino.cc/en/software). In **Boards Manager**, install **esp32 by Espressif Systems** and select **XIAO_ESP32C3**.
2. In **Library Manager**, install **Adafruit GFX Library**, **Adafruit SSD1306**, **Adafruit MPU6050**, and **DHT sensor library**. Click *Install All* when it asks about dependencies.
3. Open [`my-starbie.ino`](my-starbie.ino), plug the XIAO in over USB-C, and upload. If the port doesn't show up, hold **BOOT** on the XIAO while plugging it in.
4. You can customize your pet in the `BEGINNER SETTINGS` block at the top of the sketch. It sets starting stats, menu actions, the I2C addresses, and `USE_DHT11`. Set `RESET_SAVED_PET_ON_BOOT = true` for one upload if you want to start over with a fresh pet.

**Troubleshooting:** if the screen stays blank, run an I2C scanner. The OLED should show up at `0x3C` (some use `0x3D`) and the MPU6050 at `0x68`. If neither shows up, check the SDA/SCL pin settings described above.

## Repository contents
| File | What it is |
| :--- | :--- |
| `firstproject.kicad_pro` | KiCad project file (open this one) |
| `firstproject.kicad_sch` | Schematic |
| `firstproject.kicad_pcb` | PCB layout |
| `my_starbie_gerbers.zip` | Gerbers and drill files, ready to send to a fab |
| `my-starbie.ino` | Arduino firmware |
| `BOM.csv` / `BOM.md` | Bill of materials with purchase links |
| `JOURNAL.md` | Build log / devlog |
| `images/` | Renders and pictures |

## About
Made for the Hack Club Half Life PCB design challenge.
