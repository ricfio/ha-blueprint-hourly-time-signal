# Hourly Time Signal

> A configurable Home Assistant automation blueprint that announces the current hour on selected Alexa speakers at the start of every hour.

[![GitHub repository](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/ricfio/ha-blueprint-hourly-time-signal)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/ricfio/ha-blueprint-hourly-time-signal/blob/main/LICENSE)

## Overview

Hourly Time Signal sends an optional sound effect and/or spoken time announcement to selected Alexa speakers. The automation can be limited to a time window, selected weekdays, and runtime entity conditions.

The start and end times are both inclusive. For example, a window from `09:00` to `18:00` runs at every full hour from `09:00` through `18:00`.

## Requirements

- Home Assistant with blueprint support.
- The [Alexa Media Player](https://github.com/custom-components/alexa_media) integration for spoken announcements.
- The [Alexa Devices](https://github.com/mikechrons/alexa_devices) integration for sound effects.
- Selected speakers must be available as `media_player` entities from Alexa Media Player. Sound effects require the same speakers to also be represented by Alexa Devices.

## Installation

### Import from a published URL

Import the blueprint directly into Home Assistant using this URL:

```text
https://raw.githubusercontent.com/ricfio/ha-blueprint-hourly-time-signal/main/blueprints/automation/hourly-timer-signal.yaml
```

In Home Assistant:

1. Open **Settings → Automations & scenes → Blueprints**.
2. Select **Import Blueprint**.
3. Paste the raw URL of `hourly-timer-signal.yaml`.
4. Confirm the import.

Alternatively, use the **Import Blueprint** button below:

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fricfio%2Fha-blueprint-hourly-time-signal%2Fmain%2Fblueprints%2Fautomation%2Fhourly-timer-signal.yaml)

### Install manually

Copy the blueprint file to:

```text
config/blueprints/automation/<your_namespace>/hourly-timer-signal.yaml
```

Reload automations or restart Home Assistant if the blueprint does not appear immediately.

## Configuration

| Input | Default | Description |
| --- | --- | --- |
| Start Time | `09:00:00` | First hour at which the signal may run. |
| End Time | `18:00:00` | Last hour at which the signal may run. |
| Days of the Week | Every day | Weekdays on which the signal is active. |
| Sound Effect | None | Optional sound effect played through Alexa Devices before the announcement. |
| Announcement | No Announcement | Optional spoken announcement in Italian, English, Spanish, French, or German. |
| Voice | Alexa default | Optional Alexa voice used for the announcement. |
| Speaker devices | None | One or more Alexa Media Player speakers receiving the signal. |
| Required entities ON | None | Optional entities that must all be `on`. |
| Required entities OFF | None | Optional entities that must all be `off`. |

## Runtime behavior

1. The automation evaluates at the start of every hour.
2. It checks the configured time window and weekdays.
3. It verifies that every selected required-ON entity is `on` and every selected required-OFF entity is `off`.
4. For each selected speaker, it tries to match the corresponding Alexa Devices entity by device serial number.
5. If a matching Alexa Devices entity exists and a sound is selected, the sound effect is played.
6. If an announcement language is selected, the current hour is announced through Alexa Media Player.

Sound and announcement delivery are handled independently. If a speaker cannot be matched in Alexa Devices, its sound is skipped while its spoken announcement can still be sent through Alexa Media Player.

## Time windows

Normal windows such as `09:00` to `18:00` run from the start hour through the end hour. Overnight windows are supported: for example, `22:00` to `06:00` runs from 22:00 through 06:00, including both endpoints.

## Concurrency and limitations

- The automation uses `mode: single`; a new hourly trigger is ignored if a previous run is still active.
- The blueprint evaluates required entity states when the hourly trigger runs.
- Sound effects depend on the Alexa Devices integration and on a matching device serial number.
- If no speaker is selected, the automation has no target for delivery.

## Version

Current release: **0.1.0**.

Project repository: [ricfio/ha-blueprint-hourly-time-signal](https://github.com/ricfio/ha-blueprint-hourly-time-signal).

## License

Released under the [MIT License](LICENSE).
