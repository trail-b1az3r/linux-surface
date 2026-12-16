# Optimized battery charging

Keeping a lithium battery at 100% wears it faster. This script caps charging at a chosen level (default 80%), similar to "optimized battery charging" on other systems.

## Requirements

The kernel must expose `/sys/class/power_supply/BAT*/charge_control_end_threshold` (or `charge_stop_threshold`). This depends on the model and firmware; on devices without it the script reports so and changes nothing. Check with:

```
ls /sys/class/power_supply/BAT*/charge_control_end_threshold
```

## Installation

```
sudo install -m 755 surface-battery-limit /usr/local/bin/
sudo install -m 644 surface-battery-limit.conf /etc/
sudo install -m 644 surface-battery-limit.service /etc/systemd/system/
sudo systemctl enable --now surface-battery-limit.service
```

Edit `/etc/surface-battery-limit.conf` to change the limit.

## Usage

```
sudo surface-battery-limit on        # limit to the configured value
sudo surface-battery-limit off       # charge to 100% (e.g. before travelling)
sudo surface-battery-limit set 60
surface-battery-limit status
```

The limit may be reset by firmware after some power events, which the boot-time service does not cover. Re-run `apply` if so.

## Surface Pro 5 (2017)

The Pro 5 uses a plain ACPI battery and, as far as I know, its firmware and kernel expose no charge-limit node (unverified; run the `ls` above to check). If so, a hardware cap is impossible and `on`/`apply` will say so. Use the software fallback instead: a user timer that sends a desktop notification at the limit while on AC, asking you to unplug. It does not stop charging by itself.

```
sudo install -m 755 surface-battery-limit /usr/local/bin/
sudo install -m 644 surface-battery-limit.conf /etc/
install -Dm 644 surface-battery-limit-notify.service surface-battery-limit-notify.timer -t ~/.config/systemd/user/
systemctl --user enable --now surface-battery-limit-notify.timer
```

Skip the boot service on the Pro 5. If your Pro 5 does show a node, the hardware instructions above work as written.

This is untested on real Surface hardware; reports are welcome.
