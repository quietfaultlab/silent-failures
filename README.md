# 5 silent smart home failures: the automations

The Home Assistant files from the Quiet Fault Lab video "5 Ways My Smart Home Failed Silently (and the Fixes)".

| File | What it does |
| --- | --- |
| [01_ac_off_when_away.yaml](automations/01_ac_off_when_away.yaml) | Turns the AC off when everyone has been away for ten minutes. Named zones such as Work count as away; a lost tracker does not. |
| [02_arrival_music.yaml](automations/02_arrival_music.yaml) | Plays arrival music only after a real absence. |
| [03a_rinse_aid_notice.yaml](automations/03a_rinse_aid_notice.yaml) | Notifies once, then resets when the sensor clears. |
| [03b_cycle_start_warning.yaml](automations/03b_cycle_start_warning.yaml) | Warns from the sensor itself, never from a stored flag. |
| [04_energy_plausibility.yaml](automations/04_energy_plausibility.yaml) | Asks every evening whether the energy numbers can be true. |
| [05a_silent_sensor.yaml](automations/05a_silent_sensor.yaml) | Tells you when an important sensor goes quiet. |
| [05b_battery_check.yaml](automations/05b_battery_check.yaml) | Treats a low battery and a missing reading as two questions. |

## Use one

1. In Home Assistant, create a new automation and open **Edit in YAML**.
2. Paste the file and replace every entity name with your own.
3. Read the limits at the top of the file. Limits such as `20` or `0.5` are examples.
4. Test it, including the failure it is meant to catch, before you rely on it.

## What was tested

All seven files ran in Home Assistant 2026.12.4 with simulated devices. They were not tested with real devices or real phone notifications.

Do not use these files on their own for alarms, door locks or anything where a wrong decision is dangerous.

**Mains wiring:** if the energy check fires, do not open your electrical panel. Call a qualified electrician.

## Five questions for any automation

1. What else could this state say?
2. How long does it have to be true?
3. What clears it?
4. Could this number be real?
5. What happens if it goes quiet?

## Questions and requests

Open an issue. Tell us which device or fault you want covered, and remove addresses, names, locations and tokens before you post.

Not affiliated with the Home Assistant project. [MIT licence](LICENSE).
