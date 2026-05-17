# hid-magicmouse-dkms

Out-of-tree DKMS module for the Apple Magic Mouse 2 / Magic Trackpad 2 Linux
kernel driver (`hid-magicmouse`), with a fix for the stale battery percentage
reported on Bluetooth reconnect.

## The bug

When an Apple Magic Mouse 2 (USB-C, product ID `0x0323`) or Magic Trackpad 2
reconnects over Bluetooth, the OS immediately fires a **"Critical battery: 4%"**
notification even though the device is fully charged.

**Root cause:** The Apple BT firmware caches the battery percentage from the
previous session and returns it instantly when queried after reconnect. The
kernel's HID battery subsystem makes a synchronous `GET_REPORT` request when
upower first reads the power supply — before the device has had time to
re-measure its actual charge. This returns the stale cached value (e.g. 4%)
directly to upower, which then fires the critical low-battery notification.

## The fix

Two-part fix in `hid-magicmouse.c`:

1. **Block the initial synchronous query** (`avoid_query = true`) so upower
   sees `UNKNOWN` status instead of the stale value on first read. `UNKNOWN`
   does not trigger critical battery notifications.

2. **Delayed work (3 s after probe)** clears the block, sends `GET_REPORT`
   directly, and lets the real value (e.g. 100%) through to upower. The work
   then reschedules itself every 60 s so battery monitoring stays live.

A secondary guard in `raw_event` also suppresses spontaneous stale battery
reports (report ID `0x90`) that arrive in the first few seconds over the BT
event path.

## Affected devices

| Device | BT vendor | BT product |
|---|---|---|
| Apple Magic Mouse 2 (USB-C) | `0x004C` | `0x0323` |
| Apple Magic Trackpad 2 (USB-C) | `0x004C` | `0x0265` |

## Requirements

- Linux kernel 6.x or 7.x
- Kernel headers for your running kernel
- DKMS (`dkms` package)

On Arch Linux:
```bash
sudo pacman -S dkms linux-headers
```

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/hid-magicmouse-dkms
cd hid-magicmouse-dkms

sudo cp -r . /usr/src/hid-magicmouse-1.0
sudo dkms add hid-magicmouse/1.0
sudo dkms build hid-magicmouse/1.0 -k $(uname -r)
sudo dkms install hid-magicmouse/1.0 -k $(uname -r)
sudo modprobe -r hid_magicmouse && sudo modprobe hid_magicmouse
```

DKMS will automatically rebuild and reinstall the module whenever a new kernel
is installed (via the `AUTOINSTALL=yes` setting in `dkms.conf`).

## Verify

```bash
# Confirm the OOT module is loaded (path should contain "extra")
modinfo hid_magicmouse | grep filename

# Check DKMS status
dkms status hid-magicmouse
```

## Uninstall

```bash
sudo dkms remove hid-magicmouse/1.0 --all
sudo rm -rf /usr/src/hid-magicmouse-1.0
sudo modprobe -r hid_magicmouse && sudo modprobe hid_magicmouse
```

## Upstream

This fix is based on the mainline kernel driver at
`drivers/hid/hid-magicmouse.c`. The OOT version targets the kernel's older
battery API (`hdev->battery_avoid_query`), which is compatible with 6.x and
7.0.x kernels. The source tree version targeting the new `struct hid_battery`
API (7.1.x+) is maintained separately for upstream submission.
