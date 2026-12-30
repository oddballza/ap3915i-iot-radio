# The Bluetooth/Thread radio of the Extreme WS-AP3915i under OpenWrt

The WS-AP3915i has a second radio chip, an NXP KW41Z. OpenWrt does not use it. This page shows how to run your own
firmware on it, as a Bluetooth LE adapter or as a Thread radio.

No firmware image is included. The Bluetooth image contains two closed NXP libraries whose licence does not let us
pass it on by itself, so you build it from NXP's SDK. The Thread image is open source; you build it too.

## What the chip can do

| Use | State |
|---|---|
| Bluetooth LE (HCI adapter `hci0`) | Works. In daily use as a Home Assistant Bluetooth proxy with [btproxy](https://github.com/yuzi-co/btproxy). |
| Thread (radio for OpenThread Border Router) | Works as far as tested: the border router formed a network and it survived a reboot. No Thread device has joined it yet. |
| Zigbee | Not tried. The radio is IEEE 802.15.4, so the hardware allows it, but it needs other firmware. |
| Wi-Fi | Not possible. The chip works at 2.4 GHz but has no Wi-Fi radio. The access point's own Wi-Fi is separate and is not affected. |

One firmware fits at a time, so choose Bluetooth or Thread. You can write the other one later.

## Hardware

| Item | Value |
|---|---|
| Serial port | `serial@78b0000`, GPIO8 (to the chip) and GPIO9 (from the chip), 115200 8N1, no flow control |
| Reset | GPIO42: low holds the chip in reset, high lets it run. The sysfs number is the controller's base plus 42: 554 on OpenWrt 25.12, where the base is 512. |
| Flash 0x00000-0x03FFF | NXP KBOOT bootloader. **Never write here:** without it the chip can no longer be written over the serial port. |
| Flash 0x04000-0x7F7FF | Firmware |
| Flash 0x7F800-0x7FFFF | Factory page: checksum, radio address at 0x7F810, crystal trim at 0x7F820. **Never erase it.** |

After a reset the bootloader listens for about 5 seconds and then starts the firmware. Any byte sent in that time
keeps it in the bootloader, so nothing else may use the port.

## 1. OpenWrt with the serial port enabled

Use an OpenWrt main build that has the change "ipq40xx: ws-ap3915i: enable the IoT radio's UART". The chip is then on
`/dev/ttyMSM1`.

Releases up to 25.12 also open a login prompt on `ttyMSM1`, and that prompt keeps the chip in its bootloader. If you
add the device tree change to such a release, delete the `ttyMSM1` line from
`target/linux/ipq40xx/base-files/etc/inittab` before you build.

To find the GPIO number of the reset, take the base of the SoC's GPIO controller and add 42:

```
grep . /sys/class/gpio/gpiochip*/label /sys/class/gpio/gpiochip*/base
```

The commands below use 554. Replace it if your number differs.

## 2. Build a firmware

You need `gcc-arm-none-eabi`, CMake and Ninja.

### Bluetooth

1. Get MCUXpresso SDK **2.2.3** for the **FRDM-KW41Z** board, with the wireless examples, from
   <https://mcuxpresso.nxp.com> and accept NXP's licence. Newer SDKs are not tested.
2. Copy `nxp-sdk-2.2.3-ap3915i.patch` and `CMakeLists.txt` from `bluetooth/` into the unpacked SDK, and run there:

   ```
   patch -p1 < nxp-sdk-2.2.3-ap3915i.patch
   cmake -G Ninja -B build && ninja -C build
   arm-none-eabi-objcopy -O binary build/hci_black_box.elf ble-hci.bin
   ```

This is NXP's `hci_black_box` example with small changes: it starts above the bootloader, stays off the factory page,
takes its address and crystal trim from there, and restarts a timer the bootloader leaves running. The changed files
are BSD-3-Clause.

### Thread

```
git clone --recursive https://github.com/openthread/ot-kw41z && cd ot-kw41z
git checkout e56ce60 && git submodule update --init
git apply <this folder>/thread/ot-kw41z-ap3915i.patch
OT_CMAKE_NINJA_TARGET=ot-rcp ./script/build -DOT_RCP=ON -DOT_FTD=OFF -DOT_MTD=OFF \
  -DOT_APP_CLI=OFF -DOT_APP_NCP=OFF -DOT_APP_RCP=ON
arm-none-eabi-objcopy -O binary build/bin/ot-rcp ot-rcp.bin
```

## 3. Write it to the chip

This replaces Extreme's firmware on the chip. Keep a copy first (below): we cannot give you one.

NXP's `blhost` (in `pip install spsdk`) runs on your PC and reaches the chip through the access point. Install
`ser2net` on the access point and `socat` on the PC. Stop everything that uses the port (`kw41z-bt`, `otbr-agent`).

On the access point:

```
cat > /tmp/kw.yaml <<'EOF'
connection: &kw
  accepter: tcp,127.0.0.1,5041
  connector: serialdev,/dev/ttyMSM1,57600n81,local
EOF
ser2net -c /tmp/kw.yaml
echo 554 > /sys/class/gpio/export
```

On the PC, in two terminals:

```
ssh -N -L 5041:127.0.0.1:5041 root@<access point>
socat PTY,link=/tmp/kw41z,raw,echo=0 TCP:127.0.0.1:5041,nodelay
```

Reset the chip on the access point, then run the first `blhost` command within 5 seconds:

```
cd /sys/class/gpio/gpio554; echo low > direction; sleep 1; echo high > direction
```

```
BL="blhost -t 15000 -p /tmp/kw41z,57600"
$BL get-property 1                              # must answer before you go on
$BL read-memory 0x4000 0x7C000 backup.bin       # Extreme's firmware and the factory page
$BL flash-erase-region 0x4000 0x7B800           # stops just below the factory page
$BL write-memory 0x4000 <firmware>.bin
$BL read-memory 0x4000 <size of the file> check.bin && cmp check.bin <firmware>.bin
```

To go back, erase the same region and write the first 0x7B800 bytes of `backup.bin` to 0x4000.

Then stop `ser2net`, reset the chip once more and leave the port alone for 8 seconds.

## 4. Use it

### Bluetooth

Packages: `kmod-bluetooth`, `kmod-hci-uart`, `bluez-utils`.

```
kw41z-reset        # from openwrt/, copy it to /usr/sbin
btattach -B /dev/ttyMSM1 -P h4 -S 115200 -N
```

`-N` turns flow control off. To do this at boot, copy `openwrt/kw41z-bt.init` to `/etc/init.d/kw41z-bt`, make both
files executable and run `/etc/init.d/kw41z-bt enable`. `hci0` appears after about 12 seconds.
For Home Assistant, install [btproxy](https://github.com/yuzi-co/btproxy#openwrt).

### Thread

Package: `openthread-br`. In `/etc/config/network`:

```
config interface 'thread'
	option proto 'openthread'
	option device 'wpan0'
	option backbone_network 'lan'
	option radio_url 'spinel+hdlc+uart:///dev/ttyMSM1?uart-baudrate=115200'
```

Keep IPv6 on. Reset the chip and wait 8 seconds before `otbr-agent` starts.
