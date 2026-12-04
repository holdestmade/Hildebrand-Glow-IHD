I compared the current `main` of your repo with `megakid/ha_hildebrand_glow_ihd_mqtt` at `main` (`804a1b6`, 20 Nov 2026). The two repos don't share any git history: yours starts from an "Add files via upload" commit, not a GitHub fork. So this is a file-by-file comparison, not a commit list.

## Packaging and metadata

| | Upstream | Your repo |
|---|---|---|
| Component folder | `custom_components/hildebrand_glow_ihd_mqtt/` | `custom_components/hildebrand_glow_ihd/` (the integration's `domain` is `hildebrand_glow_ihd` in both) |
| Display name | "Hildebrand Glow IHD MQTT" | "Hildebrand Glow IHD" |
| Version | 1.9.3 | 3.3.2 |
| Codeowner, docs and issue links | `@megakid` and the megakid repo | `@holdestmade` and your repo |
| Minimum HA version (`hacs.json`) | 2026.4.0, plus a runtime `MIN_HA_VERSION` check of 2024.12 | 2026.8.0, with no runtime check |
| `hacs.json` | Also sets `domains: ["sensor"]` and `country: ["GB"]` | Only `name`, `homeassistant` and `render_readme` |
| Tests | `tests/` (config flow and sensor tests), `pytest.ini`, `requirements_test.txt` | None |
| README | A short install guide | Rewritten: features, a table of devices, upgrade notes for 2.x, 3.3.0 and 3.3.2, HACS and manual install, an AI-disclosure badge |

## Setup (`__init__.py`)
- **Waits for MQTT.** If MQTT isn't ready yet, setup fails and Home Assistant retries later. Upstream doesn't wait.
- **Stores settings with the entry.** Upstream keeps them in a shared `hass.data` dictionary.
- **Options take effect.** Values from the Configure dialog override the original setup values. In upstream, `__init__` only reads the original values, so options changes are effectively ignored.
- **Supports unloading.** Your repo has `async_unload_entry`, and the MQTT subscription is removed on unload. Upstream has neither, so the integration can't be cleanly reloaded.
- **Changing the device ID.** The entry's unique ID is updated to match, and entities and devices left from the old ID are removed.
- **Input cleanup.** The device ID and topic prefix are cleaned up by helpers in a new `util.py`. Empty input falls back to the defaults.

## Setup dialog (`config_flow.py`)
- The device ID and topic prefix are cleaned up when you submit them.
- The Configure dialog reloads the integration after saving.
- The Configure dialog rejects a device ID that another entry already uses, with an "already_configured" error.
- The Configure dialog fills in your current settings. Upstream reads only the options, so on the first edit it shows the defaults.
- The entry title is "Glow IHD (<id>)" or "Hildebrand Glow IHD".

## Sensors (`sensor.py`)
**Devices.** Upstream creates one device, "Glow Smart Meter <id>". Yours creates three: **In-home display**, plus **Electric smart meter** and **Gas smart meter**, which are linked as connected via the display.

**Naming.** Your entities use Home Assistant's device-prefixed names in sentence case, such as `Import today`. Upstream uses full names such as `Smart Meter Electricity: Import (Today)`. Unique IDs still come from the old names, so history carries over.

**Entities your repo adds or removes:**
- Adds **Last seen**, a timestamp diagnostic.
- Removes the **Software version** and **Hardware** sensors. Those values now appear as version fields on the In-home display device page, and the old entities are deleted on upgrade.
- **HAN status** is capitalised.
- The **HAN RSSI** and **HAN LQI** icons show 0–4 signal bars.

**Other behaviour changes:**
- **MQTT subscription:** yours subscribes to `<prefix>/<device_id>/#`, so the broker filters by device. Upstream subscribes to `<prefix>/#` and filters in code.
- **Topic matching:** yours matches on exact topic endings such as `/STATE` and `/SENSOR/electricitymeter`, and ignores unexpected topics. Upstream uses regex searches on the topic.
- **Bad data:** yours catches invalid JSON and bad sensor values and logs them.
- **Time zones:** an invalid time zone falls back to Home Assistant's own time zone with a warning.
- **Unit rate and standing charge:** in yours these have no state class. Upstream marks them `TOTAL`.
- **Entity type:** yours uses `SensorEntity`; upstream uses `RestoreSensor`.
