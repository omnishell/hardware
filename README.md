```python
       /00                      /00
      | 00                     |__/
  /0000000  /000000  /00    /00 /00  /0000000  /000000
 /00__  00 /00__  00|  00  /00/| 00 /00_____/ /00__  00
| 00  | 00| 00000000 \  00/00/ | 00| 00      | 00000000
| 00  | 00| 00_____/  \  000/  | 00| 00      | 00_____/
|  0000000|  0000000   \  0/   | 00|  0000000|  0000000
 \_______/ \_______/    \_/    |__/ \_______/ \_______/
```

# About

`device` is a unified device management tool for the [Omni framework](https://github.com/omnishell/omni). It manages displays, networks, Wi-Fi, Bluetooth, USB, PCI, audio, power, backlight, input devices, and cameras.

# Install

## Dependencies

- `bash`
- `awk`
- Linux sysfs (used as fallback when module tools are absent)
- Optional: `xrandr`, `nmcli`, `bluetoothctl`, `lsusb`, `lspci`, `pactl` or `amixer`, `xinput`, `v4l2-ctl`, `xbacklight`

## Installation

```bash
omni providers install omni
omni tools use device --provider omni
```

# Basic Usage

```bash
# List all devices
device ls

# Manage displays and Wi-Fi
device monitor ls
device wifi ls

# Adjust default audio volume
device audio set 75
```

# Docs

For more details, see [docs/](docs/) or execute `omni doc device`.
