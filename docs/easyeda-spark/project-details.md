<!--
Project Details for the EasyEDA Spark 2026 application form.
Copy everything below the "---" line into the form.
Lines that start with [UPLOAD IMAGE: ...] are instructions for the person
filling in the form: upload the named repository file at that position,
then delete the instruction line. Do not paste them into the form.
-->

---

# Video link:
[UPLOAD VIDEO LINK: paste the YouTube URL of the Kachi Button demo here, or delete this section if there is no video yet]

# Project introduction
Kachi Button is an open-source, programmable keychain keyboard with three mechanical keys. "Kachi" is the Japanese onomatopoeia for a click. Carry the satisfying click of a mechanical key in your pocket, plug it into any computer over USB-C, and each key types a phrase you choose. Out of the box the keys send "Go Go!", "Hi!", and "Thx". The device appears as a standard USB HID keyboard, so it works on any OS with no driver, and all hardware files, 3D models, and firmware are published under the Apache 2.0 license.

[UPLOAD IMAGE: images/product/golden-kachi-button.jpg — finished Kachi Button with the keyring, held in a hand]

# Project function
Each of the three keys sends a text macro with one press. This makes Kachi Button useful in several situations:

* Quick in-game chat: "Go Go!", "Hi!", and "Thx" without touching the main keyboard.
* Recurring prompts to AI assistants and coding agents: assign "OK", "Continue", or "Do it" to a key and confirm with a single click.
* Any phrase you type too many times a day: a greeting, a sign-off, a ticket prefix, or a stock reply.
* A fun first electronics and 3D-printing project for kids and beginners, because the whole design is open and the enclosure needs no screws.

Every key can be reconfigured from the host over USB. Text (up to 32 printable ASCII characters), repeat count (1–99), and the interval between repeats (0–60,000 ms) are stored in the MCU's DataFlash, so settings survive power loss. The easiest way to change the key map is the web settings page at [https://kachibutton.com](https://kachibutton.com): open it in Chrome, click Connect USB, edit the three keys, and save, with no software to install. A Python command-line tool is also provided, and new firmware can be uploaded from the host without opening the case.

[UPLOAD IMAGE: images/kachi-button-product.png — product rendering with the USB-C cable]

# Project Parameters
* MCU: WCH CH552E (8051 core, built-in USB, 24 MHz internal clock, no external crystal), MSOP-10.
* Interface: USB-C, USB 2.0 full speed, standard HID boot keyboard with 8-byte reports at 10 ms polling. Powered from USB VBUS; no battery.
* Keys: three MX-compatible mechanical switches (one 33 x 18 mm upper key, two 25 x 18 mm lower keys). 15 ms debounce, internal pull-ups.
* Status LED: one 0603 LED showing HID entry, key presses, save completion, and firmware-update wait states.
* Protection: SRV05-4 TVS array on the USB data and CC lines; 5.1 kΩ CC pull-downs for USB-C sink detection.
* PCB: two layers, 1.6 mm, approximately 55 x 41 mm with R5 corners; thirteen components, all on the top side; 0402 passives; labeled test pads for GND, 5V, 3V3, D+, D−, and RST.
* Settings: three macros, each with text, repeat count, and interval, stored as a CRC-checked record in the 128-byte DataFlash.
* Firmware: about 9.8 KB of the 14 KB application flash; built with CH55xduino (SDCC) and flashed with wchisp.
* Enclosure: 3D-printed PLA, 63.3 x 47.2 x 23.25 mm, screwless snap-fit top and bottom, keyring ear. Keycaps are 3D-printed with raised legends.

# Principle analysis (Hardware description)
The hardware consists of four parts: the USB-C power and data interface, the CH552E main controller, the key input section, and the status LED.

USB VBUS powers the CH552E directly through its VCC pin, with 100 nF and 1 µF bypass capacitors. The V33 pin is only the internal regulator bypass node and carries a 100 nF capacitor; no external 3.3 V regulator is required. The USB-C connector's two D+ contacts are joined, as are the two D− contacts, and they go to the CH552E's native USB pins P3.6 and P3.7 through the SRV05-4 protection array. CC1 and CC2 each have their own 5.1 kΩ pull-down so the device is recognized as a USB sink. The SBU pins are unused. Because the CH552 has an internal USB transceiver and clock, no crystal and no USB series resistors are needed.

The three mechanical switches connect GPIO pins P1.5, P1.6, and P1.7 to GND. The firmware enables the internal pull-ups and debounces the inputs, so a pressed key reads LOW. The status LED is driven by sinking current: VBUS → 1 kΩ → LED → P1.4, and a LOW output turns it on.

[UPLOAD IMAGE: images/product/pcb.jpg — 3D rendering of the v1 PCB with switches]

[UPLOAD IMAGE: pcb/v1/images/v1-top.png — top copper, silkscreen, and test pads]

[UPLOAD IMAGE: pcb/v1/images/v1-bottom.png — bottom copper and ground pour]

Both layers use solid GND pours with stitching vias around the perimeter. There are no mounting holes: the enclosure retains the PCB with snap fits, so the only holes on the board are the switch holes. Keycap outlines are drawn on the top silkscreen as mechanical references.

On the firmware side, the CH552E runs as a boot-protocol HID keyboard. One physical press sends the whole macro as a sequence of key-down and key-release reports. Configuration uses vendor control requests on endpoint 0, so no CDC serial port or extra interface is needed; the same requests also let the host ask the device to enter the native WCH ISP bootloader for firmware updates.

# Software code
Full source, including firmware, host tools, the browser settings page, PCB exports, and 3D models, is on GitHub:
[https://github.com/CreatorKanata/kachi-button](https://github.com/CreatorKanata/kachi-button)

Key map changes need no installation: connect the device and open [https://kachibutton.com](https://kachibutton.com) in Chrome. The same page is in the repository under configure-html/ and talks to the device directly with WebUSB.

Configuring a key from the Python tool:

```
# Read all keys and save status.
python3 firmware/configure.py get

# A single top-key press types "Go!" three times with 250 ms gaps; persist it.
python3 firmware/configure.py set 0 --text 'Go!' --repeat 3 --interval-ms 250 --save
```

Uploading new firmware from the host (no key gesture needed):

```
make flash-first  # first flash or recovery: device already in WCH ISP
make flash        # later updates: device running as a Kachi Button
```

# Announcements
* Use a US/ABC-compatible keyboard layout on the host. The firmware sends US keycodes and does not perform IME conversion or Unicode input.
* On macOS, the Keyboard Setup Assistant appears on first connection. Dismiss it with Quit; a three-key device cannot complete the full-keyboard identification.
* Keep only one Kachi Button connected while uploading firmware. The uploader refuses multiple targets.
* The CH552E has no crystal; keep the USB D+/D− traces short and symmetric, and keep the bypass capacitors close to the VCC and V33 pins.
* Settings are stored as a single record. A power loss during the brief save window can reset the keys to defaults; just save again.
* The USB VID:PID (1209:c55d) is the CH55xduino development identifier, not an allocated production ID.

# Assembling processes
1. Order the PCB with SMD assembly (BOM and pick-and-place files are in the repository). The switches and USB-C connector are through-hole/mixed mounting.
2. Flash the firmware with wchisp while the blank CH552 is in its factory ISP mode.
3. 3D-print the enclosure top and bottom and the three keycaps (3MF/STL files in the repository).
4. Press the three keycaps onto the switch stems.
5. Place the PCB in the enclosure bottom and snap the top on. No screws are needed.
6. Attach the keyring, connect USB-C, and press a key to test.

[UPLOAD IMAGE: images/product/assembly.jpg — assembling PCBs, enclosures, and keycaps into finished units (note: this photo shows a person; use it only if you are comfortable with that)]

[UPLOAD IMAGE: images/enclosure/KachiButton-Enclosure-PLA-v1-2.jpg — keycaps seated in the PLA enclosure]

# Finished product display
[UPLOAD IMAGE: images/product/golden-kachi-button.jpg — assembled Kachi Button with the keyring]

[UPLOAD IMAGE: images/enclosure/KachiButton-Enclosure-PLA-v2.png — rendering of the PLA v2 enclosure and keycaps]
