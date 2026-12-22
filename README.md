# ducttape-smartcar

> An ESP32-C3-based smart car controlled entirely from a browser — no app required. Features PWM motor control, OLED expressions, buzzer melodies, an autonomous square-path routine, and a custom 2-layer PCB.

[中文文档](README_CN.md) · [Hardware docs](hardware/README.md)

An ESP32-C3 smart car project. Connect your phone to the car's Wi-Fi hotspot, then drive it, switch between three speed levels, play melodies, change OLED expressions, and run an automatic square-path routine — all from a web console in the browser.

> The web console is implemented with the ESP32's SoftAP + WebServer (connect to the hotspot and open `http://192.168.4.1`); it is **not** a traditional BLE Bluetooth link.

## Features

- **Motion control**: forward, backward, left, right, stop (hold to move, release to stop)
- **Three speed levels**: slow `80`, medium `150`, fast `255` (PWM duty cycle)
- **Sound**: buzzer plays the Super Mario theme and TAKEDISKRUSH melodies
- **Automatic stunt**: one-tap square path (forward 1 s → right turn 2 s, repeated four times)
- **OLED expressions**: SSD1306 128×64 shows neutral, happy, upset, look-left, look-right, with automatic blinking animation
- **Image display**: a built-in bitmap of the character "豪" on the OLED
- **Web console**: control from any phone or PC browser — no app to install

## Hardware design (PCB / schematic)

Full schematic, PCB layout, bill of materials and pin mapping in [`hardware/`](hardware/):

| File | Description |
| --- | --- |
| [`hardware/README.md`](hardware/README.md) | Hardware overview, pin mapping, wiring guide |
| [`hardware/schematic_P1.svg`](hardware/schematic_P1.svg) | Schematic (JLC EDA P1, 15 components) |
| [`hardware/pcb_layout.svg`](hardware/pcb_layout.svg) / [`pcb_top.png`](hardware/pcb_top.png) | PCB layout / top assembly preview |
| [`hardware/PARTS_AND_PINS.md`](hardware/PARTS_AND_PINS.md) | Component identities, per-pin nets, layout coordinates |
| [`hardware/DESIGN_BRIEF.md`](hardware/DESIGN_BRIEF.md) | Design requirements, decisions and iteration log |

- Board outline **85 × 65 mm**, 2 layers, double-sided GND pour, four M3 mounting holes, official DRC passed
- Controller: ESP32-C3 Super Mini; TB6612FNG socket (two 1×8 headers); 0.96" I²C OLED socket; passive buzzer
- Motor outputs: one **1×2 header** on each board edge (J5 motor A / J6 motor B) for direct Dupont-wire connection

## Hardware and pins

| Function | GPIO |
| --- | --- |
| OLED SDA | 4 |
| OLED SCL | 5 |
| Motor standby STBY | 10 |
| Motor A: IN1 / IN2 / PWM | 0 / 1 / 2 |
| Motor B: IN1 / IN2 / PWM | 3 / 6 / 7 |
| Buzzer | 20 |

- Dev board: `esp32-c3-devkitm-1`
- Display: SSD1306 128×64 I²C (address `0x3C`)
- Motor driver: dual H-bridge with STBY pin (e.g. TB6612FNG)

## Build and flash

The project uses [PlatformIO](https://platformio.org/):

```bash
# Install the PlatformIO IDE extension in VS Code, then open this folder
pio run -e esp32-c3-devkitm-1          # build
pio run -e esp32-c3-devkitm-1 -t upload # flash
pio device monitor                      # serial monitor, 115200
```

Libraries (declared in `platformio.ini`):

- `adafruit/Adafruit SSD1306@^2.5.7`
- `adafruit/Adafruit GFX Library@^1.11.9`

> Default upload port is `COM3`; adjust `upload_port` in `platformio.ini` as needed.

## Usage

1. On power-up, the ESP32-C3 creates a Wi-Fi hotspot named `DuctTape`, password `12345678`.
2. Connect your phone or PC to the hotspot.
3. Open `http://192.168.4.1` in a browser (if occupied, use the IP printed on the serial monitor).
4. Use the on-screen arrow buttons to drive, or the music / stunt / speed / expression buttons.

Web commands are sent via `GET /cmd?action=<command>`:

| Command | Action |
| --- | --- |
| `F` / `B` / `L` / `R` / `S` | Forward / backward / left / right / stop |
| `S1` / `S2` / `S3` | Slow / medium / fast |
| `M1` / `M2` | Play Super Mario / TAKEDISKRUSH |
| `T1` | Automatic square path |
| `E0` ~ `E4` | Neutral / happy / upset / look-left / look-right |
| `H` | Show the "豪" bitmap |

## Project structure

```
├── platformio.ini     # PlatformIO config and dependencies
├── src/
│   ├── main.cpp       # Main firmware: motors, OLED, buzzer, WebServer
│   └── pic.h          # OLED bitmap data
├── include/           # Header directory
├── lib/               # Local libraries
└── test/              # Test directory
```

## License

MIT License — see [LICENSE](LICENSE).
