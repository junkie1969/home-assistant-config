# Home Assistant Config

Configuration, automations and documentation for my home automation setup.

## Platform

| Component | Detail |
|---|---|
| Home Assistant | Docker container on a Synology DS1815+ NAS |
| Zigbee coordinator | SLZB-06M |
| Zigbee integration | ZHA, with [ZHA Toolkit](https://github.com/mdeweerd/zha-toolkit) for group and binding work |
| Wall panels | Tuya multi-gang Zigbee panels |
| Flows | Node-RED |

## Design approach

- Each wall panel keeps its original gang wired to the normal circuit, so the house still works as an ordinary dumb-switch home.
- Extra gangs added to each panel are used for smart-only purposes, such as multi-location control and scenes (for example, dimming the chandelier for movie watching).
- Smart features live in Home Assistant and travel with the system if the house is sold. The wall panels stay with the house.

## Repository layout

```text
.
├── README.md
├── docs/                      # Write-ups for individual setups
├── automations/               # Automation YAML
├── nodered/                   # Node-RED flow exports
├── configuration.yaml
└── .gitignore
```

## Documentation

- [Hall Light](docs/hall-light.md): three Zigbee wall panels controlling one light, using a ZHA group and a queued sync automation.

## Notes

- Secrets and runtime data (`secrets.yaml`, `.storage/`, databases, logs) are excluded via `.gitignore`.
- UI-created helpers live in `.storage`, so their definitions are documented in `docs/` instead of stored in the repo.
