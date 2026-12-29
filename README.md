# AutoRoller

**English** · [Español](README.es.md)

Home Assistant blueprint to automatically open and close your home's blinds/rollers, choosing **for each month of the year** whether to use a fixed schedule, the sun elevation or the minutes from sunrise/sunset.

[![Import the blueprint into your Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Falbertogagogarcia%2FAutoRoller%2Fmain%2Fblueprints%2Fautomation%2Fautoroller.yaml)

## Features

- **Mode per month**: fixed schedule, sun elevation, minutes from sunrise/sunset or disabled, set month by month.
- **Copy a month's schedule**: pick “Same as <month>” as the mode of any other month and it will use the same mode, percentages, times, elevations and minutes. If you change the source month, every month copying it changes too.
- **Opening and closing percentage per month**: how far the covers open (100% = fully open) and how far they close (100% = fully closed; 70% = stays 30% open). Values below 100% require covers that support positioning.
- **Fixed schedule**: opening and closing time for each month.
- **Sun elevation**: opens when the rising sun goes above the opening elevation and closes when the setting sun drops below the closing elevation (in degrees; 0° = horizon).
- **Minutes from sunrise/sunset**: opens the given minutes after sunrise and closes the given minutes after sunset. Negative values act before the event (e.g. `-30` = half an hour before). Accurate to within a minute or two.
- **Outdoor temperature limit** (optional): only closes if the outdoor temperature is below a threshold. Accepts a sensor or a `weather.*` entity.
- **Close postponed to 00:00** (optional): if closing is blocked by temperature, the cover closes at midnight.
- **Global switch** (optional): an `input_boolean` or `switch` helper that turns the automation on or off for all covers.
- **Bilingual blueprint**: every text in the blueprint is shown in Spanish and English.

## Requirements

- Home Assistant 2024.6 or later.
- The **Sun** integration (`sun.sun`), enabled by default.

## Installation

**With the button**: click “Import the blueprint” above.

**Manually**: copy [`blueprints/automation/autoroller.yaml`](blueprints/automation/autoroller.yaml) to `config/blueprints/automation/autoroller/autoroller.yaml` and, in Settings → Automations & scenes → Blueprints, click “Reload”.

Then create an automation from the **AutoRoller** blueprint.

## Global switch

The blueprint cannot create the helper; create it first:

- **UI:** Settings → Devices & services → Helpers → Create helper → Toggle.
- **YAML** (in `configuration.yaml` or a package; then reload helpers or restart):

```yaml
input_boolean:
  roller_automation:
    name: Roller automation
    icon: mdi:window-shutter-auto
```

If you only have one blind/roller automation, you can also leave the field empty and turn the `automation.*` entity itself on or off.

## Known limitations

- If Home Assistant restarts right at the moment of opening or closing, that command is lost.
- A close postponed to 00:00 is lost if Home Assistant restarts or automations are reloaded before midnight.
- When the global switch is turned back on, whatever was skipped while it was off is not run.

## License

[MIT](LICENSE) © 2026 Alberto Gago
