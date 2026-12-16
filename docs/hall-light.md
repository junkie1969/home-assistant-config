# Hall Light: multi-location Zigbee switching

Three Tuya Zigbee wall panels control one hall light from three places. Home Assistant (ZHA) keeps them in sync, and a dashboard Template Light controls all three at once.

## Hardware

| Location | Panel | Hall gang | Entity | Notes |
|---|---|---|---|---|
| Kitchen | Tuya TS0004 (4 gang) | Position 1, endpoint 1 | `light.kitchen_dining_light` | Wired to the actual hall light. This is the source of truth for state. |
| Stairwell Top | Tuya 3 gang | Position 1, endpoint 1 | `light.stairwell_top_hall` | Replaced the Terrace panel in Dec 2026. Mirror control only. |
| Laundry | Tuya TS0003 (3 gang) | Position 3, endpoint 3 | `light.laundry_hall` | Mirror control only. |

- Coordinator: SLZB-06M, running ZHA.
- Home Assistant runs in Docker on a Synology DS1815+.
- Extra gangs on each panel are free for other automations, such as chandelier dimming.

## How it works

1. **Zigbee group:** ZHA group `Hall Light`, ID `1` (`0x0001`). It was created in the ZHA UI with no devices added there. Members are added directly on each device with ZHA Toolkit, so the UI shows 0 devices. That is expected.
2. **Dashboard control:** a Template Light helper sends one Zigbee group command for On or Off. Its state template is `{{ is_state('light.kitchen_dining_light', 'on') }}`.
3. **Wall panel sync:** an automation sends a group On or Off whenever any of the three Hall entities changes state. It uses `mode: queued` with `max: 10`, which prevents a rapid on/off from leaving a panel out of step. See `automations/hall_light_sync.yaml`.

## Group membership

Add each panel's Hall endpoint to group 1 using ZHA Toolkit. The domain is `zha_toolkit`, with underscores.

```yaml
action: zha_toolkit.add_group
data:
  ieee: light.stairwell_top_hall   # or the device IEEE
  endpoint: 1                      # Laundry uses endpoint 3
  command_data: 1                  # group ID
```

Check membership with `zha_toolkit.get_groups`. Tuya panels report the group on every endpoint. This is a reporting quirk, and only the Hall gang responds to the group command.

Remove a device from the group with `zha_toolkit.remove_all_groups` (or `remove_group` with `command_data: 1`). Do this before reusing a panel elsewhere.

## Group commands

Template Light turn on:

```yaml
action: zha.issue_zigbee_group_command
data:
  group: 1
  cluster_id: 6
  cluster_type: in
  command: 1
```

Template Light turn off uses the same action with `command: 0`.

## Known limitations

- The panels list OnOff only as an input cluster and can't send group commands themselves. Sync between panels needs Home Assistant running. If HA is down, only the Kitchen relay still switches the actual light locally.
- If a panel is removed or replaced, the Zigbee group membership stays on the physical device. Clear it with `zha_toolkit.remove_all_groups` before reusing the panel.
- On sale of the house, the smart gangs only work with a Zigbee coordinator. The original dumb circuits continue to work normally.

## Change log

- 2026-12: Terrace Hall panel replaced by Stairwell Top (3 gang). The sync automation triggers were updated. The old Terrace panel will be re-homed in January and its groups cleared first.
