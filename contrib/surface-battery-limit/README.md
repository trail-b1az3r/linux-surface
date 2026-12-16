# Optimized battery charging

Keeping a lithium battery at 100% wears it faster. This script caps charging at a chosen level (default 80%), similar to "optimized battery charging" on other systems.

## Requirements

The kernel must expose `/sys/class/power_supply/BAT*/charge_control_end_threshold`. This depends on the model and firmware; on devices without it the script reports so and changes nothing. Check with:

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

This is untested on real Surface hardware; reports are welcome.
