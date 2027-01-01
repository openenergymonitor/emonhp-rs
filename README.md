# emonHP Firmware

This contains the firmware for the [emonHP2](https://github.com/openenergymonitor/emonhp) heatpump monitoring system.

## Using the firmware

The emonHP has a small command set, accessible through the UART on the Pi's GPIO14/15 (pins 8 and 10), which appears on the Pi as `<STM32_SERIAL_PORT>` (115200, 8N1, `\r`,
`\n`, or `\r\n` line endings).

> [!IMPORTANT]
> **Placeholder:** `<STM32_SERIAL_PORT>` is the Linux device for the STM32 command port. It is still to be confirmed; it is likely `/dev/serial0`, but this depends on the emonSD image's Bluetooth and UART settings. The following commands are available:

- `?`       : show the help text.
- `b<x>`    : x = blank -> show MBus state, x = 0 -> MBus OFF, x = 1 -> MBus ON.
- `h`       : turn the emonHP system off.
- `i<x>`    : x = blank -> show interrupt state, x = `4` -> clear MBus interrupt.
- `v`       : display version information.

> [!NOTE]
> `h` is optional. Normally, shut down the same way as on the first emonHP: use the Shutdown page on the display (or `sudo poweroff`), wait for the Pi to halt, then unplug. The board keeps the Pi powered until `h` is sent, so without it nothing changes.
>
> `h` is only needed if you want the Pi's power switched off, rather than the Pi left halted. It removes power from the Pi after a 30 second countdown, whatever the Pi is doing, and does not shut Linux down. If you use it:
>
> 1. Send `h` over the command port.
> 2. Run `sudo poweroff` on the Pi straight away, so Linux has shut down before the countdown ends.
>
> Once the Pi has powered off there is no way to send `h`, so it must be in this order. Unplug and reconnect the USB-C power to turn the emonHP back on.

## Installing the firmware

> [!NOTE]
> If you buy a system from the [OpenEnergyMonitor shop](https://shop.openenergymonitor.org) the Raspberry Pi will be configured and the firmware installed already.

### Raspberry Pi

After cloning the repository, in `scripts/` run `sudo setup_pi.sh`. This will enable the required UART instances on the GPIO header. You will need to restart the Pi for this to take effect.

The following serial ports will then be available:

- Modbus: `/dev/ttyAMA3`
- M-Bus: `/dev/ttyAMA5`

### Microcontroller Firmware

> [!NOTE]
> There are no pre-built releases yet, so for now the firmware must be [compiled from source](#compiling). Once releases are available, most users will use those, and will only need to compile for features or fixes that are not in a release, or if they are developing the firmware.

#### Uploading

Uploading needs `openocd`. Install it on the machine that does the flashing (the Pi, if flashing from the Pi):

`sudo apt install openocd -y`

If you compiled the firmware on another computer, copy the `.elf` to the Pi first, for example:

`scp target/thumbv6m-none-eabi/release/emonhp-rs.elf pi@<pi-address>:~/`

When you have the firmware binary available:

- If you have the Raspberry Pi attached to the GPIO pins, in `scripts` on the Pi run `./flash_pi.sh <path to .elf>`. This uses the SWD pins on the 40-pin header (GPIO16 and GPIO20), so no external programmer is needed.
- If you are using an external debugger, run `openocd -f openocd.cfg -c program <path to .elf> verify reset exit`.

#### Compiling

You will need to have the [Rust compiler installed](https://rust-lang.org/tools/install/). After installation restart shell or run `source "$HOME/.cargo/env"` to add path to current shell

The STM32C031K6U used by the emonHP2 uses an ARM Cortex-M0+ core, which maps to the `thumbv6m-none-eabi` target triple so run the following to install the component:

`rustup target add thumbv6m-none-eabi`

To build the firmware, run `cargo build`. This will build the debug version of the firmware. To build the release version, run `cargo build --release`.

The release build file to upload can be found in `target/thumbv6m-none-eabi/release/emonhp-rs` this is a ELF file but without the extension, renaming it will make the workflow cleaner:

`mv target/thumbv6m-none-eabi/release/emonhp-rs target/thumbv6m-none-eabi/release/emonhp-rs.elf`

> [!TIP]
> It is strongly recommended to compile the firmware on a reasonably powerful device. While it is possible to compile on the Raspberry Pi, it will take around 10-15 minutes on a Raspberry Pi 4 with 1 GB of RAM.

## Using emonHP2 with emonHub

### How it fits together

The STM32 does **not** pass meter data through. The M-Bus and RS485 interfaces on the emonHP2 board are wired directly to the Raspberry Pi's hardware UARTs, and [emonHub](https://github.com/openenergymonitor/emonhub) reads the meters from those ports itself, using the same M-Bus and Modbus interfacers as the first emonHP:

| Interface | Pi UART | Linux device | emonHub interfacer |
|---|---|---|---|
| RS485 (Modbus electricity meters) | UART3, GPIO4/5, RTS on GPIO7 | `/dev/ttyAMA3` | `[[SDM120]]` (`EmonHubMinimalModbusInterfacer`) |
| M-Bus (heat meter) | UART5, GPIO12/13 | `/dev/ttyAMA5` | `[[MBUS]]` (`EmonHubMBUSInterfacer`) |
| STM32 command port | UART0, GPIO14/15 | `<STM32_SERIAL_PORT>` | Not used by emonHub |

The STM32's role is to switch M-Bus power, detect M-Bus faults, drive the LEDs and OLED splash screen, and supervise power to the Pi. emonHub does not need to talk to it in normal operation.

### Setting up the Raspberry Pi

These steps start from a standard [emonSD image](https://docs.openenergymonitor.org/emonsd/download.html) on a Raspberry Pi 4.

1. **Enable the UARTs.** From this repository, run `sudo scripts/setup_pi.sh` (see [Raspberry Pi](#raspberry-pi) above). This enables UART3 in RS485 mode, so the kernel drives the transceiver direction pin (GPIO7), and UART5 for M-Bus.

2. **Set the GPIO and OneWire configuration.** Standard emonSD images are set up for the emonPi3, which holds GPIO17 low and uses GPIO27 and GPIO22 for OneWire. On the emonHP2, GPIO17 is the push button, GPIO27 is the DHW status input, and the two OneWire inputs are on GPIO22 and GPIO0. Remove the emonPi3 lines and add the emonHP2 OneWire overlays:

    ```
    sudo sed -i -e '/^# emonSD: emonPi3 only/d' -e '/^gpio=17=op,dl/d' -e '/^dtoverlay=w1-gpio/d' /boot/firmware/config.txt
    echo "dtoverlay=w1-gpio,gpiopin=22" | sudo tee -a /boot/firmware/config.txt
    echo "dtoverlay=w1-gpio,gpiopin=0" | sudo tee -a /boot/firmware/config.txt
    ```

    Check the end of the file with `tail /boot/firmware/config.txt`: the new lines should be in the `[all]` section. Sensors on both OneWire inputs appear together under `/sys/bus/w1/devices/`, so emonHub's `[[DS18B20]]` interfacer reads them all without needing to know which input each is on.

3. **Reboot** so the UART and OneWire changes take effect: `sudo reboot`.

4. **Install the emonHP2 emonHub configuration**, and save it as the factory default so `factoryreset` restores it:

    ```
    sudo cp /opt/openenergymonitor/emonhub/conf/emonhp2.default.emonhub.conf /etc/emonhub/emonhub.conf
    sudo cp /etc/emonhub/emonhub.conf /etc/emonhub/emonhub.conf.factory
    sudo systemctl restart emonhub
    ```

    Then, in the local Emoncms (**Setup > EmonHub > Edit config**), set `apikey` in `[[emoncmsorg]]` to your emoncms.org write API key (or `senddata = 0` to log locally only), and set the meter addresses to match your meters. Check **Setup > EmonHub > View log** for errors and **Inputs** for data arriving.

5. **Set up the display and push button.** emonHP2 support is on the `unify-lcd` branch of emonPiLCD, which is still being tested. It shows the emonHP data page automatically when the `heatpump` node is present. The push button GPIO is a setting, `button_gpio`, which defaults to 4 (emonPi2 and the first emonHP); the emonHP2 button is on GPIO17. Switch to the branch, set the button in the local config file, and restart emonPiLCD:

    ```
    cd /opt/openenergymonitor/emonPiLCD
    git fetch && git checkout unify-lcd
    sudo mkdir -p /etc/emonpilcd
    printf '[general]\nbutton_gpio = 17\n' | sudo tee /etc/emonpilcd/emonpilcd.cfg
    sudo systemctl restart emonPiLCD
    ```

    Settings in `/etc/emonpilcd/emonpilcd.cfg` override the defaults in the repository's `emonPiLCD.cfg`. The file is outside the repository, so emonPiLCD updates don't overwrite it or conflict with it. Don't edit `emonPiLCD.cfg` or `emonPiLCD2.py` in the repository for this.

    > [!NOTE]
    > On the emonHP2, GPIO4 is the RS485 transmit pin (UART3 TX). If `button_gpio` is left at 4, emonPiLCD detects that UART3 is enabled (`/dev/ttyAMA3` exists) and does not attach the button, so the Modbus meters keep working. It logs an error in `/var/log/emonpilcd/emonpilcd.log` asking for `button_gpio = 17`. If the button does nothing, check for this message.

The rest of the setup (device templates, feeds and the My Heatpump app) is the same as for the first emonHP: see the [emonHP technical guide](https://docs.openenergymonitor.org/emonhp/technical.html). The difference is the `gpio` node. emonHP2 reads the DHW status input on pin 13, so that input is `pin13`, not `pin15`, and it also has a `pin12` input for the M-Bus fault line (see [M-Bus power and faults](#m-bus-power-and-faults)). Use the **emonHP2 DHW status and M-Bus fault** device template for the `gpio` node, not the v1 **DHW Diverter digital** template. It logs DHW status to `heatpump_dhw`, as on the first emonHP, and the M-Bus fault to `heatpump_mbus_fault`.

### M-Bus power and faults

- M-Bus power is switched **on** when the STM32 starts.
- If the M-Bus draws too much current (for example, a shorted or miswired bus), the STM32 switches the bus **off**, flashes the M-Bus LED red, and drives the interrupt line to the Pi (GPIO18, pin 12) high.
- The bus **stays off** until it is re-enabled over the command port with `b1`, or the fault is cleared with `i4` (which leaves the bus off; send `b1` to turn it back on). Fix the wiring fault first.
- While the bus is off, emonHub will log M-Bus read failures and heat meter inputs will stop updating.

The emonHP2 emonHub configuration reads the interrupt line with a second digital input interfacer, `[[mbus_fault]]`. This gives an input `pin12` on the `gpio` node: `1` while the bus is switched off due to a fault, `0` otherwise. With the emonHP2 device template it is logged to the `heatpump_mbus_fault` feed, so a gap in the heat data can be matched to an M-Bus fault, including remotely. On the display, the emonHP Data page shows `HEAT: M-Bus FAULT` instead of the heat reading while the fault is present (emonPiLCD `unify-lcd` branch).

> [!NOTE]
> Nothing re-enables the bus automatically yet: after fixing the fault, send `b1` over the command port.

To send commands, open the command port with any serial terminal, for example `picocom` (`sudo apt install picocom`):

```
picocom -b 115200 <STM32_SERIAL_PORT>
```

Exit `picocom` with `Ctrl-A` then `Ctrl-X`.

### Meter tools

The M-Bus and Modbus scripts in [usefulscripts](https://github.com/emoncms/usefulscripts) (on emonSD at `/opt/emoncms/modules/usefulscripts`) are used to scan for meters and set their addresses. They default to the first emonHP's USB readers (`/dev/ttyUSB0` and `/dev/ttyACM0`). On the emonHP2, use:

- M-Bus (`usefulscripts/mbus`): `/dev/ttyAMA5`, entered when asked or set in `config.ini`.
- Modbus (`usefulscripts/modbus`): `/dev/ttyAMA3`. For `scan.py`, edit `PORT` at the top of the script; `sdm120_set_address.py` asks for the port.

Only one program can use a serial port at a time, so stop emonHub first and start it again afterwards:

```
sudo systemctl stop emonhub
# run the scripts
sudo systemctl start emonhub
```

See the [emonHP technical guide](https://docs.openenergymonitor.org/emonhp/technical.html#meter-tools) for what each script does.

### LEDs

| LED | Colour | Meaning |
|---|---|---|
| PWR | Red | Power on |
| PWR | Green | STM32 firmware running |
| M-Bus | Green | M-Bus power enabled |
| M-Bus | Yellow | M-Bus power disabled |
| M-Bus | Flashing red | M-Bus overcurrent fault |

## Getting in contact

Issues can be reported:

- As a [GitHub issue](https://github.com/openenergymonitor/emonhp/issues).
- On the [OpenEnergyMonitor forums](https://community.openenergymonitor.org).

Please include as much information as possible (run the `v` command on the serial link, including at least:

- The emonHP hardware and firmware version.
- A full description, including a reproduction if possible, of the issue.

## Contributing

Contributions are welcome! Small PRs can be accepted at any time. Please get in touch before making _large_ changes.

> [!NOTE]
> Please bear in mind that this is an open source project and PRs and enhancements may not be addressed quickly, or at all. This is no comment on the quality of the contribution, and please feel free to fork as you like!
