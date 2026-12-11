# Tuya EV Charger Local (Home Assistant)

Local Home Assistant integration for Tuya EV chargers over LAN using `tinytuya`.

Simplified fork of [lachand/EV_charger](https://github.com/lachand/EV_charger)
by Valentin Lachand Pascal ([@lachand](https://github.com/lachand)). The solar
surplus, vehicle and charge-planning features of the original were removed;
only the charger's own data points are exposed. Selected fixes from upstream
are ported back.

Tested charger reference: `de-portable-ev-charger-3-5kw-v2`

## Quickstart

1. Add this repository in HACS (`Integrations` > `Custom repositories` > `Integration` category).
2. Install `Tuya EV Charger Local`, then restart Home Assistant.
3. Collect `host`, `device_id`, `local_key` (see section below).
4. Add the integration from `Settings` > `Devices & Services`. The setup can scan
   the LAN for the charger or take the host manually.

## Get the local_key

Recommended method (TinyTuya + Tuya IoT Cloud):

1. Create a developer account on https://iot.tuya.com.
2. Create a Smart Home cloud project.
3. Link your Tuya/Smart Life app account to that project.
4. Run:

```bash
python -m tinytuya wizard
```

5. Enter API Key, API Secret and region.
6. Read `device_id` and `local_key` from output or generated `devices.json`.

Notes:

- If you re-pair/reset the device, `local_key` can change.
- `local_key` is a secret.

## Options

- `scan_interval`
- `charger_profile` (`depow_v2`, `generic_v1` or `custom_json`)
- `charger_profile_json` (optional, custom DP mapping)

## Changing IP, local key or charger (Reconfigure)

**Settings → Devices & services → Tuya EV Charger Local → ⋮ → Reconfigure**
changes the IP address, device ID, local key or protocol version without
deleting the integration - e.g. after re-pairing the charger in the app (which
gives it a new local key) or after a warranty swap. Entity ids, history, energy
statistics and automations are kept: the entities stay keyed on the device ID
the integration was first set up with. With a new device ID the stored MAC is
dropped and learned again from the next discovery. A device ID that another
charger of this integration already uses is refused.

The new settings are checked against the charger before they are saved. The
charger accepts one local connection at a time, so if the check fails while the
integration is polling, try again.

## Exposed entities

- `switch`: charging session, NFC, scheduled charging, auto-start lock
- `number`: current setpoint
- `select`: current setpoint (presets, only values the charger accepts)
- `time`: schedule start / end
- `sensor`: voltage, current and power (L1), temperature, status, work state,
  session duration / energy, last session duration / energy, plus diagnostics
  (countdown, self-test, alarm, available currents, product variant, readings
  unchanged for)
- `button`: reboot charger

L1 current and power read 0 whenever the charger is not charging (some
firmwares keep echoing the last value); voltage stays live. Power is computed
as voltage x current.

### Where status and alarms come from

The status follows DP 101, whose codes DEPOW documents (shared in
lachand/EV_charger discussion #113): 101 sleep, 200 plugged in, 201 charge
finished, 202 charge scheduled (what the auto-start lock shows while a car
waits), 204 paused, 300 charging. DP 109, the state string, is only used when
DP 101 carries no known code - on firmware 1.9.7 it freezes (on SLEEP once the
display goes dark, on WAIT under the auto-start lock). `sensor.work_state_debug`
still shows the raw DP 109 value.

Codes 400-507 on DP 101 (and the alarm DP 104, when reported) are protection
alarms: `sensor.alarm` carries `code` and `reason` (e.g. 400
`overcurrent_protection`, 501 `leakage_current_protection`, 502 `relay_fault`)
and keeps the last one (`last_alarm`, `last_code`, `last_reason`,
`last_alarm_seen_at`) after it clears, until Home Assistant restarts.

`sensor.readings_unchanged_for` counts the seconds since voltage, current,
temperature or the session counters last changed. When the charger cannot
reach the Tuya cloud, its module may serve cached values; a long value while
not charging shows that.

The reboot button writes DP 142. DEPOW's file labels 142 "restore factory
settings" (and 141 "restart"), but on firmware 1.9.7 pressing it was seen to
reboot the charger and keep the pairing (lachand/EV_charger). Use it sparingly.

## Auto-start lock

The charger starts charging as soon as a car is plugged in, and its firmware
ignores the settings meant to change that (DP 154 `x_socket_cfg`, DP 190
`x_plug_charge` - tested on firmware 1.9.7). It does, however, wait for its
own schedule: in scheduled mode it only charges inside the window, and a
manual start does not override that.

`switch.autostart_lock` uses this. While on:

- the charger is parked in scheduled mode with a one-minute window about 12 h
  ahead, moved again once it gets closer than 6 h - so it never comes round
- `switch.charge_session` on switches scheduled mode off, and the charger
  starts; off (or unplugging the car) parks it again
- the schedule entities (`switch.scheduled_charging`, schedule start/end) are
  managed by the lock and show as unavailable; time-based charging belongs in
  Home Assistant (e.g. a scheduler driving `switch.charge_session`)

Because the charger enforces the schedule itself, the lock also holds while
Home Assistant is down (the window is only moved while it runs; if it is down
for more than ~6 h the charger may charge for one minute when the window comes
round). Turning the lock off switches scheduled mode off: a car that is plugged
in starts charging.

## Device triggers

Available in the automation editor: `charge_started`, `charge_complete`,
`fault`, `plugged_in`, `unplugged_while_charging`.

## Tools

`tools/capture_dps.py` records the charger's data points over time and prints
what changed and when (ported from lachand/EV_charger). Run it on a machine in
the charger's network with the integration disabled (one local connection at a
time), with `pip install tinytuya`:

```bash
read -rs TUYA_LOCAL_KEY && export TUYA_LOCAL_KEY   # paste the key, Enter
python3 tools/capture_dps.py --device-id <device_id> --host <ip> \
    --duration 600 --out capture.jsonl
```

Start/stop a charge, change the current or unplug while it runs, and note the
time. Optional experiments for values that look frozen: `--updatedps`,
`--write-188`, `--write-188-every SECONDS`, `--write-150-same-every SECONDS`
(see `--help`). The key is never printed or written to the output file.

`tools/tuya_autodetect_test.py` tests the network discovery.

## Notes

- The charger accepts a single local connection. Keep the Smart Life / Tuya app
  closed on the LAN, or polls and commands will fail intermittently.
- If the charger gets a new IP via DHCP, the integration rescans the LAN and
  follows it automatically.
