# DIYVendingMachine
proof of concept of a nn-money veniding machine

## Hardware

### Sequent Microsystems 4-Relay 4-Input HAT (S-I-010)

This machine is a Raspberry Pi plus .NET proof of concept. A barcode scan identifies the person, and there is no payment device. The I/O card for that machine is a Sequent Microsystems Four Relays four HV Inputs HAT, part number S-I-010.

The four relays can switch vending motors or solenoids. The four optically isolated inputs can read sensors or switches (a vend-complete switch or a door switch, for example). This repository does not show a wiring diagram for those loads or sensors, so none is given here.

Published sources for this card do not all agree. The sections below say which source each figure comes from. The conflicts are collected under [Where the sources disagree](#where-the-sources-disagree).

DigiKey hosts that user's guide as `SM-I-010.pdf`. The PDF title page says User's Guide Version 4.0 and does not print a part number. The board-layout figure in it is marked V4.0. The string `S-I-010` does not appear on the manufacturer's current product page. The DigiKey filename is the published model string that was actually retrieved; treat S-I-010 and SM-I-010 as the same card unless the board in hand says otherwise.

### What the card is

From User's Guide Version 4.0:

- Stackable Raspberry Pi expansion card, compatible in that guide with Raspberry Pi Zero through 4.
- Four relays with normally open and normally closed contacts, and a status LED for each relay. The relay LED is on the long edge and lights when that relay is energized.
- Four universal optically isolated digital inputs, 3 V to 240 V AC or DC, each with a status LED that lights when a signal is present.
- A power LED. On the version 4 board it flashes at a 0.5 s interval while the onboard processor is running.
- A general-purpose pushbutton. A script on the Pi can use it to run a command or shut the Pi down. The processor can also pull Raspberry Pi pin 37 (GPIO26) low, and the button can be read over I2C.
- An RS-485 port with TVS protection, for MODBUS to other industrial equipment.
- Up to eight cards on one Pi: 32 relays and 32 inputs. The cards share I2C and, in the guide's wording, use two GPIO pins for that bus, leaving the other 24 GPIO pins free. The pushbutton uses GPIO26 in addition to those two I2C pins.
- Pluggable connectors. The guide specifies 26–16 AWG wire.
- The same mechanical format as other Sequent Microsystems industrial cards, including their downloadable 3D-printed stackable enclosure.

Version 4 replaced the earlier I/O expander with a local processor. The guide's "new in version 4" list is: RS-485 that can run with no Raspberry Pi, MODBUS so a PLC can control the card, transition counters, cumulative and pulse-per-second counters, two quadrature encoder inputs, and PWM measurement (fill factor and frequency) on each input.

The current product page adds, for the latest release of this same product name: Raspberry Pi Zero through 5, a hardware watchdog, field firmware update over I2C, and an industrial power option. It lists software beyond the guide's command line, Node-RED, and Python: CODESYS, OpenPLC, Home Assistant, and an Arduino library. Those extra items are on the product page; this repository does not use them.

The GitHub repository [SequentMicrosystems/4rel4in-rpi](https://github.com/SequentMicrosystems/4rel4in-rpi) is the driver for this HAT at hardware version 4.0 and later. The same repository also drives a different product, the Smart Relays HAT. Commands and Python methods for load-current sensing and thermistors belong to that other card. They are not features of the 4-relay 4-input HAT.

### Electrical specifications

#### Relay contacts

| Rating | Source |
| --- | --- |
| 8 A / 240 VAC and 8 A / 30 VDC, NO and NC on every relay | User's Guide v4.0 features list. The guide's general description also says loads up to 8 A and 240 V. |
| 8 A / 240 VAC or 24 VDC, contact types NO and NC | Current product page, electrical specifications table |
| Up to 10 A at 240 VAC or 24 VDC | Current product page overview only. The electrical specifications table on that same page says 8 A. |

Each relay coil is powered from 5 V (product page). The guide does not publish a coil voltage separately from the card's 5 V supply.

Status LEDs: one per relay, lit when the coil is energized, and one per input, lit when that input is high (user's guide).

#### Optically isolated inputs

The inputs are optically isolated and accept AC or DC (user's guide general description: 3 V to 240 V AC or DC). Each channel has two signal terminals plus a common, so a low-voltage source and a high-voltage source use different screws.

| Item | User's Guide v4.0 | Current product page |
| --- | --- | --- |
| Low-voltage range | Features list: 3 V–24 V, AC/DC. Layout-figure terminal label: `3-24V`. | Overview: 3–24 V. Interfaces table and electrical table: 3 V–30 V on the low-voltage port. The electrical table says **DC** for that range. |
| High-voltage range | Features list: 24 V–240 V, AC/DC. Layout-figure terminal label: `48-240V`. | Overview: 24–240 V. Interfaces table and electrical table: 30 V–240 V AC/DC. |
| Input current | Not stated | Typical 5 mA, maximum 50 mA |
| Series resistor | Not stated | 2.2 kΩ on the low-voltage input, 120 kΩ on the high-voltage input |
| Isolation resistance | Not stated | Minimum 10<sup>12</sup> Ω |

#### Counters, encoders, and PWM

Every input can count transitions, report a cumulative count or a pulses-per-second rate, measure PWM fill factor and frequency, and be paired as a quadrature encoder. Pairing is input 1 with 2, and input 3 with 4 (user's guide and the Python library docstring).

| Function | User's Guide v4.0 | Product page and GitHub README (v4.0 and later) |
| --- | --- | --- |
| Transition counter | Up to 400 Hz | Up to 4 kHz |
| Cumulative count or pulses per second | Up to 400 Hz | Up to 4 kHz |
| Quadrature encoders (two) | Up to 400 pulses per second | Up to 4000 pulses per second |
| PWM fill factor and frequency | Better than 1% resolution up to 100 Hz, 5% up to 500 Hz | 1% resolution up to 100 Hz, 5% up to 500 Hz (GitHub README: less than 1% up to 100 Hz, 5% up to 500 Hz) |

The PWM numbers match. The counter and encoder limits in the version 4.0 PDF are ten times lower than the current product page and the driver README. Both are quoted above; neither was "corrected."

The Python library documents a filtered input read (`get_ac_in`) whose filter rejects 50 Hz so an AC signal still reads as present. The MODBUS map calls the same bits filtered input state for sensing AC. That filter is in the driver, not in the version 4.0 user's guide text.

Version 4 also makes the four input LEDs programmable: auto (follow the input) or manual (software controlled). That is in the driver and in MODBUS (`LED*_MAN`), not in the user's guide text.

### Power

The card needs 5 V, from the Raspberry Pi 40-pin header or from its own pluggable power connector. Relay coils are on that 5 V rail.

| Item | User's Guide v4.0 | Current product page |
| --- | --- | --- |
| Card current, all relays off | 10 mA at 5 V | 10 mA |
| Card current, relays on | 400 mA at 5 V with all relays on | About 80 mA for each energized relay |
| Power connector | Can supply up to 4 A | 5 V / 8 A pluggable connector |
| Protection | 3 A resettable fuse | 3 A onboard resettable fuse |
| Supply recommendation | 5 V regulated, 3 A or higher | If the 2-pin connector is powered, the Pi does not need its own supply |
| Stack power | A stack of up to eight cards can be powered from any card in the stack | Same idea: the connector can feed the Pi |

The guide also lists Raspberry Pi consumption as 250 mA at 5 V, and up to 2 A. That is the Pi, not the HAT.

The product page describes a separate **industrial** build that accepts 5 V or 10–24 VDC and has a step-down converter rated 5 V at 4 A continuous, 5 A peak, to the Pi. The SM-I-010 user's guide does not describe that build. Do not assume the board in this project is the industrial version.

### I2C, stack level, and GPIO

The Pi talks to the card only over I2C. The current product page names the pins: **GPIO2 (SDA)** and **GPIO3 (SCL)**. The version 4.0 guide says the bus uses two GPIO pins and does not name them. Both sources, and the guide's board-layout text, also use **GPIO26 (header pin 37)** for the pushbutton.

Up to eight cards share the bus. Stack position is 0 through 7.

- User's Guide v4.0: three stack-level jumpers, the three right-hand positions of header **J3**, silkscreened **ID2, ID1, ID0** from left to right. Two jumpers are in the kit. A single card does not need them. Eight cards need twelve jumpers in total (the guide's count). Cards can sit in any physical order.
- The J3 silkscreen, left to right, is `485-TERM`, `485-TX`, `485-RX`, `ID2`, `ID1`, `ID0`. The three left positions are RS-485, described below. The guide's figure shows a jumper pattern for each stack level 0–7. Level 0 is the empty pattern, which matches "no jumpers for one card."
- Current product page: a six-position DIP switch instead of jumpers. The published switch table names **TERM** (RS-485 termination), **ID2** (stack bit 2, MSB), **ID1** (stack bit 1), and **ID0** (stack bit 0, LSB). The page says different Sequent HAT types can share one stack.

#### I2C address

The software this guide tells you to install uses one address map. The guide text states two others.

| Stack level | Address used by the current `4rel4in` driver and by the current product page |
| --- | --- |
| 0 (no ID jumpers; the single-card default in the v4.0 guide) | `0x0E` |
| 1 | `0x0F` |
| 2 | `0x10` |
| 3 | `0x11` |
| 4 | `0x12` |
| 5 | `0x13` |
| 6 | `0x14` |
| 7 | `0x15` |

`SLAVE_OWN_ADDRESS_BASE` in `src/4rel4in.h` and `_CARD_BASE_ADDRESS` in the Python library are both `0x0E`. The address is `0x0E + stack`, stack 0–7. The product page states the range `0x0E`–`0x15`.

User's Guide v4.0 contradicts itself and both of those:

- Stack Level Jumpers section: the card occupies `0x20`–`0x27`.
- Software Setup section: the card occupies `0x38`–`0x3F`.

No later sentence in that PDF picks one. The driver the same PDF tells you to clone does not use either range. After install, `4rel4in -list` scans stack levels 0–7 at `0x0E` plus the level and prints which levels answer.

`DIYVendingMachine.Test` opens I2C bus 1 at address `0x10` and writes `0xFF` to register `0x01`. The comment in that file calls `0x10` an example address for an ADC or sensor. `0x10` is stack level 2 **only if** the base is `0x0E`. Writing `0xFF` is not how this card turns a relay on: register `0x01` takes a channel number 1–4. That sample is not a driver for this HAT.

### Connectors, terminal layout, and mounting

#### Kit and mounting (User's Guide v4.0)

- One 4-RELAYS-4-INPUTS card.
- Four M2.5×18 mm male-female brass standoffs, four M2.5×5 mm brass screws, four M2.5 brass nuts.
- Two jumpers (for a multi-card stack; not used for a single card).
- The mating connector plugs. The guide does not count them. The current product page lists eight 3-pin female plugs and two 2-pin female plugs, and it specifies 30–16 AWG wire (the guide says 26–16 AWG).

The card plugs onto the Pi's 40-pin GPIO header. The mechanical drawing in the v4.0 guide dimensions the board at **93.0 mm by 56.0 mm**, with four mounting holes. The same drawing also shows 58.0 mm, 23.5 mm, 7.5 mm, 5 mm × 8, and 29.0 mm as locating dimensions. The card fits Sequent's 3D-printed modular enclosure, linked from the product page downloads. Other Sequent cards can be stacked in any order. A card from another vendor can share the stack only if it does not use the same I2C address.

#### Terminal layout (v4.0 board-layout figure)

Left edge, top to bottom:

| Connector | Terminals, top to bottom |
| --- | --- |
| RS-485 | The top pin is marked `A`. The figure labels the connector `RS485`. A `B` pin name was not readable on the figure. |
| Input 4 | `3-24V`, `IN4-COM`, `48-240V` |
| Input 3 | `3-24V`, `IN3-COM`, `48-240V` |
| Input 2 | `3-24V`, `IN2-COM`, `48-240V` |
| Input 1 | `3-24V`, `IN1-COM`, `48-240V` |

Right edge, top to bottom:

| Connector | Terminals |
| --- | --- |
| Power | `+5V` and `GND` |
| OUT1 through OUT4 | One 3-pin plug each. The figure prints the relay contact symbol on each plug and labels them `OUT1`…`OUT4`. It does not print the words NO, COM, and NC on the screws. The guide text says every relay has normally open and normally closed contacts. |

Bottom edge, silkscreen LED labels left to right: `PWR`, `IN1`, `IN2`, `IN3`, `IN4`, `OUT1`, `OUT2`, `OUT3`, `OUT4`.

J3 is the 2×6 jumper block described above. The figure also shows a 2-pin header marked `RST` and a second jumper block marked `J2`. The user's guide text does not say what `RST` or `J2` do. The pushbutton described in the text is a separate part from that `RST` header.

#### RS-485 jumpers (User's Guide v4.0)

- `485-TERM` (leftmost): install only on the last card of an RS-485 chain.
- `485-TX` and `485-RX`: install both to drive the transceiver from the Raspberry Pi serial port. Remove both to let the onboard processor drive it.

The guide does not name the Pi UART pins. The current product page says RS-485 mode is selected in software (`4rel4in -h` for the commands) and that the port can be either a MODBUS RTU slave with no Pi required, or a passive RS-485 bridge for the Pi. MODBUS register maps for hardware v4 and later are in the driver repo: [MODBUS.md](https://github.com/SequentMicrosystems/4rel4in-rpi/blob/main/MODBUS.md).

### Software setup

The MVC project targets `net10.0` and already references `System.Device.Gpio` 4.2.0. Nothing in the repository installs the Sequent command line or talks to this HAT's registers correctly yet.

#### Enable I2C

The driver README:

```bash
sudo raspi-config
```

Choose **Interface Options**, then **I2C**, then **Yes**.

The version 4.0 guide shows an older `raspi-config` menu: **Interfacing Options**, then **P5 I2C**.

#### Command line

From the driver README and the v4.0 software-setup section. The guide's quick-start page earlier in the same PDF clones `4relplus-rpi` and runs `4relplus`; the software-setup page and the current GitHub repo both use `4rel4in-rpi` and the `4rel4in` command. Use the second one.

```bash
sudo apt-get update
sudo apt-get install git
cd
git clone https://github.com/SequentMicrosystems/4rel4in-rpi.git
cd 4rel4in-rpi
sudo make install
4rel4in -h
```

The upstream README types the update command as `sudo apt-get udate`. The command above is the corrected spelling. Update a clone you already have with:

```bash
cd ~/4rel4in-rpi
git pull
sudo make install
```

The first argument of most commands is the stack level, 0–7. Examples taken from the driver source and from [MODBUS.md](https://github.com/SequentMicrosystems/4rel4in-rpi/blob/main/MODBUS.md):

```bash
4rel4in -list                  # how many cards, and which stack levels
4rel4in 0 fwrd                 # firmware version
4rel4in 0 relwr 2 1            # relay 2 on
4rel4in 0 relwr 2 0            # relay 2 off
4rel4in 0 relrd 2              # read relay 2 (prints 0 or 1)
4rel4in 0 relrd                # all four relays as a bitmap, 0..15
4rel4in 0 reltest              # cycle relays until a key is pressed
4rel4in 0 inrd 2               # digital input 2
4rel4in 0 inrd                 # all four inputs as a bitmap
4rel4in 0 acinrd 2             # input 2 after the AC filter
4rel4in 0 cfgcntwr 2 1         # enable the counter on input 2
4rel4in 0 cntrd 2              # cumulative count, input 2
4rel4in 0 cntrst 2             # reset that count
4rel4in 0 cntppsrd 2           # pulses per second, input 2
4rel4in 0 cfgencwr 1 1         # encoder 1 (inputs 1 and 2) on
4rel4in 0 encrd 1              # encoder 1 count
4rel4in 0 pwmrd 2              # PWM fill factor, percent, input 2
4rel4in 0 freqrd 2             # PWM frequency, Hz, input 2
4rel4in 0 brd                  # pushbutton now: 1 pushed, 0 released
4rel4in 0 blrd                 # 1 if the button was pushed since the last read
4rel4in 0 cfg485wr 1 9600 1 0 1
# MODBUS RTU, 9600 baud, 1 stop bit, no parity, slave address base 1
```

`4rel4in -h <command>` prints the help for one command, for example `4rel4in -h relwr`. The product page's relay self-test description says each relay is cycled at a 0.5 s interval. The `reltest` command in the driver turns the four relays on and off in sequence until a key is pressed.

The same binary includes current-sensor and thermistor commands (`crtrd`, `trd`, and others) and a `save` command whose help text says "For Smart Relays firmware 1.06 and up." Those are for the other HAT in this repository.

Firmware update, from the product page: stop anything else using the card, then from a clone of the driver repo run `./update` in the `update/` directory with the stack level 0–7. The procedure and the recovery notes are in [update/README.md](https://github.com/SequentMicrosystems/4rel4in-rpi/tree/main/update).

#### Python

PyPI project [sm-4rel4in](https://pypi.org/project/sm-4rel4in/) 1.0.6, by Sequent Microsystems. It depends on `smbus2`. The import package is `sm_4rel4in`. The driver README installs it as `SM4rel4in` (PyPI names are case-insensitive) and one line of that README says `SMm4rel4in`, which is a typo.

```bash
sudo pip3 install sm-4rel4in
```

```python
import sm_4rel4in

card = sm_4rel4in.SM4rel4in(stack=0, i2c=1)  # i2c=1 is the Pi's default bus
card.set_relay(2, 1)          # relay 2 on; any non-zero value turns it on
print(card.get_relay(2))      # 0 or 1
print(card.get_all_relays())  # bitmap, bit 0 is relay 1, value 0..15
print(card.get_in(1))         # digital input 1
print(card.get_ac_in(1))      # input 1, 50 Hz filter
card.set_count_cfg(1, 1)
print(card.get_count(1))      # unsigned 32-bit count
print(card.get_pps(1))
card.set_encoder_cfg(1, 1)    # encoder 1 uses inputs 1 and 2
print(card.get_encoder(1))
print(card.get_pwm_fill(1))   # percent, two decimal places
print(card.get_frequency(1))  # Hz
```

`stack` is 0–7. The library raises if the card does not answer at `0x0E + stack`.

#### .NET

Sequent's product page does not list a C# or .NET library. The `4rel4in-rpi` repository has no C# project, and no official NuGet package for this HAT turned up in a search. Talk to the card with `System.Device.I2c` from the `System.Device.Gpio` package, which this solution already references.

There is no standalone I2C register-map datasheet. The map the driver actually uses is the `I2C_MEM_*` enum in [`src/4rel4in.h`](https://github.com/SequentMicrosystems/4rel4in-rpi/blob/main/src/4rel4in.h), and the same offsets are constants in `python/sm_4rel4in/__init__.py`. The published [MODBUS.md](https://github.com/SequentMicrosystems/4rel4in-rpi/blob/main/MODBUS.md) map is for RS-485, not for these I2C offsets.

These offsets match in both the C header and the Python library:

| Offset | Name | Access | Contents |
| --- | --- | --- | --- |
| `0x00` | relay value | read/write | Bits 0–3 are relays 1–4. Bit 0 is relay 1. Write `0` for all off, `15` for all on. |
| `0x01` | relay set | write | Write the channel number, 1–4, to turn that relay on. |
| `0x02` | relay clear | write | Write the channel number, 1–4, to turn that relay off. |
| `0x03` | digital inputs | read | Bits 0–3 are inputs 1–4. |
| `0x04` | AC-filtered inputs | read | Same bit order, after the 50 Hz filter. |
| `0x05`–`0x08` | input LEDs | read/write | LED value, set, clear, and mode (0 = follow the input, 1 = manual). |
| `0x09` | count enable | read/write | Bit per input. |
| `0x0A` | encoder enable | read/write | Encoders 1 and 2. |
| `13` | pulse counts | read | Four unsigned 32-bit counts, 4 bytes each. The Python library reads them little-endian. Writing the channel number (1–4) to offset 61 resets that counter. |
| `29` | pulses per second | read | Four unsigned 16-bit values, 2 bytes each, little-endian in the Python library (`read_word_data`). |
| `37` | encoder counts | read | Two signed 32-bit counts, little-endian. Writing the encoder number (1–2) to offset 63 resets that encoder. |
| `45` | PWM fill | read | Four 16-bit values. The Python library divides the word by 100 and returns percent. The C header's scale constant is `PWM_IN_FILL_SCALE` (100). |
| `53` | PWM frequency | read | Four 16-bit values, Hz, little-endian in the Python library. |

The C header places the hardware-revision byte at `0x78`. The Python library uses `122` (`0x7A`) for that byte. Those two files disagree, so this table does not use the revision registers.

Bus 1 (`/dev/i2c-1`) is the bus the Python constructor calls the Raspberry Pi default. The address below is the driver base, stack 0. See the address conflict above before trusting it on a given board.

```csharp
using System.Device.I2c;

const int stackLevel = 0;
int address = 0x0E + stackLevel;

using I2cDevice card = I2cDevice.Create(
    new I2cConnectionSettings(busId: 1, deviceAddress: address));

// Relay 2 on: write channel number 2 to the relay-set register.
card.Write(new byte[] { 0x01, 2 });

// Relay bitmap. Bit 0 is relay 1.
byte[] relays = new byte[1];
card.WriteRead(new byte[] { 0x00 }, relays);

// Digital inputs. Bit 0 is input 1.
byte[] inputs = new byte[1];
card.WriteRead(new byte[] { 0x03 }, inputs);
```

`WriteRead` is the SMBus "write the register address, then read" transfer that `smbus2.read_byte_data` uses. A bare `Read` does not select a register on this card.

### Where the sources disagree

These were checked against the version 4.0 PDF, the current product page, and the `4rel4in-rpi` source. They are not resolved here.

- **I2C base address.** Driver and product page: `0x0E` plus stack level 0–7. User's Guide v4.0: `0x20`–`0x27` in one section and `0x38`–`0x3F` in another.
- **Stack hardware.** Guide: jumpers on J3. Product page: a DIP switch with ID0, ID1, ID2, and TERM.
- **Relay contact rating.** Guide features: 8 A / 240 VAC and 8 A / 30 VDC. Product-page electrical table: 8 A / 240 VAC or 24 VDC. Product-page overview: 10 A at 240 VAC or 24 VDC.
- **Input ranges.** Guide features: 3–24 V and 24–240 V, AC/DC. Guide silkscreen: `3-24V` and `48-240V`. Product-page electrical table: 3–30 V DC and 30–240 V AC/DC.
- **Wire gauge.** Guide: 26–16 AWG. Product page: 30–16 AWG.
- **Counter and encoder speed.** Guide: 400 Hz and 400 pulses per second. Product page and GitHub README: 4 kHz and 4000 pulses per second. PWM resolution matches.
- **Pi models.** Guide: Zero through 4. Product page: Zero through 5, 40-pin header.
- **Coil current.** Guide: 10 mA with all relays off, 400 mA with all on. Product page: 10 mA off, about 80 mA per energized relay.
- **Which GPIO pins the I2C bus uses.** Product page: GPIO2 and GPIO3. The v4.0 guide says two pins and does not name them. GPIO26 / pin 37 for the pushbutton is in both.
- **Hardware revision register.** C header `0x78`, Python constant `122`.
- **NO/COM/NC screw order, RS-485 pin B, and the `J2` and `RST` headers.** The layout figure does not label them in text the guide explains. Not guessed.
- **A single official .NET library.** None found.

### References

- Product page (current specs, downloads for user's guides V1–V3, V4, and V5, schematics, CAD): <https://sequentmicrosystems.com/products/four-relays-four-inputs-for-raspberry-pi>
- User's Guide Version 4.0, model SM-I-010 (the PDF read for this page): <https://media.digikey.com/pdf/Data%20Sheets/Sequent%20Microsystems/SM-I-010.pdf>
- Driver, command line, Python library, MODBUS map, firmware update: <https://github.com/SequentMicrosystems/4rel4in-rpi>
- Python library API write-up: <https://github.com/SequentMicrosystems/4rel4in-rpi/blob/main/python/README.md>
- PyPI: <https://pypi.org/project/sm-4rel4in/>
- I2C register enum: <https://github.com/SequentMicrosystems/4rel4in-rpi/blob/main/src/4rel4in.h>
- `System.Device.I2c` (package `System.Device.Gpio`): <https://www.nuget.org/packages/System.Device.Gpio> and <https://learn.microsoft.com/en-us/dotnet/api/system.device.i2c.i2cdevice.create>
