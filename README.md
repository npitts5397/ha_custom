# IMPORTANT NOTE

This repository's content is being migrated to a better structured repository. For any missing blueprints,
please see https://github.com/npitts5397/home-assistant-config.

## ha_custom

This repository holds various blueprints and scripts for Home Assistant written by N Pitts.

## Blueprints
Blueprints are effectively templates used for creating automations, scripts, etc. in Home Assistant. These are in `blueprints/`.
 * `apply_native_light_effects_on_scene_activation.yaml` - Automation to apply native light effects to bulbs when a scene is activated.
 * `apply_state_by_option_change.yaml` - Automation to turn entities on or off based on the selected option of an input select.
 * `fan_timer_controller_mqtt.yaml` - Automation to turn a fan off after a countdown, with configurable button behavior for Inovelli Blue Series switches (event entity, or MQTT topic for now). Helpers are optional and make it restart-safe. The optional LED countdown needs `scripts/fan_led_countdown.yaml`.
 * `fountain_low_water_alert.yaml` - Automation to send a notification when a fountain's water level is low.
 * `holiday_scene_selector.yaml` - Automation to set an appropriate scene during the holidays (needs updating).
 * `illuminance_sensor_monitor_z2m.yaml` - Automation to publish an MQTT payload when an illuminance (lux) sensor goes above or below a set threshold.
 * `install_toggle_adaptive_lighting_manual_control_script.yaml` - Script blueprint to toggle manual control of Adaptive Lighting switches.
 * `live_update_notification.yaml` - Automation to show a live phone notification while something is running (appliances, EV charging, navigation, etc.). iPhone support is untested.
 * `media_scene_selector.yaml` - Automation for monitoring a playback device and setting a Home Assistant helper.
 * `smart_adaptive_lighting_scene_activator.yaml` - Smart Adaptive Lighting and Scene Activator (SALSA). Automation to set lights based on switch and Adaptive Lighting states. Requires a switch with an event entity.
 * `streaming_playback_sync.yaml` - Automation to control a playback device (e.g. a soundbar) based on a streaming device's playback state.
 * `weather_alert_notifications.yaml` - Automation to send National Weather Service alerts to phones, with urgency matched to the alert. iPhone support is untested.

### On hold
Unfinished or paused blueprints, in `blueprints/on-hold/`.
 * `configure_inovelli_vzm31sn.yaml` - Script to configure Inovelli VZM31-SN switches via Zigbee2MQTT.
 * `smoker_temps.yaml` - Notes for a smoker temperature alert blueprint.

### Archived
Old blueprints that are no longer maintained, in `blueprints/archived/`.

## Automations
Automations written for my own setup. Entity IDs need changing before use elsewhere.
 * `fan_auto_off_countdown.yaml` - The original fan auto-off countdown. Replaced by the `fan_timer_controller_mqtt.yaml` blueprint.
 * `switch_control_outdoor_accent_lights.yaml` - Turns outdoor accent lights on and off on a schedule, with a random delay.

## Scripts
Various custom scripts for performing actions in Home Assistant.
 * `apply_adaptive_lighting_to_z2m_groups_that_are_turned_off.yaml` - Applies Adaptive Lighting to Zigbee2MQTT groups that are turned off.
 * `apply_hue_effect_z2m_group.yaml` - Applies a native Hue effect to each light in a Zigbee2MQTT group.
 * `fan_led_countdown.yaml` - Shows a fan's remaining time on an Inovelli Blue Series switch's LED bar. Used by the fan timer blueprint.
 * `inovelli_blue_led_blueprint.yaml` - Script created from the `zanix/inovelli_blue_led_zigbee2mqtt.yaml` blueprint.
 * `media_group_toggle.yaml` - Adds a player to, or removes it from, a Music Assistant group.
 * `media_volume_step.yaml` - Nudges a media player's volume up or down, with a maximum.
 * `set_effects_source.yaml` - Switches a light between native, LedFx and HyperHDR effects.
 * `set_hue_light_default_scene.yaml` - Sets Hue scenes based on the home phase helper.
 * `set_hue_light_default_scene_plex_optional.yaml` - Same as above, with optional scenes for media playback.
 * `set_hue_scene_on_media_state.yaml` - Sets a Hue scene based on a media player's playback state.

## Other
 * `dashboards/spaces/` - Decluttering card templates used by my Spaces dashboard (reference copies).
 * `esp32-config/` - ESPHome configuration for TrainBLE, a Bluetooth controller for a model train.
 * `rest_commands/` - REST commands to start and stop HyperHDR instances. Used by `scripts/set_effects_source.yaml`.
 * `templates/` - Template sensors for the last LedFx effects and for Zigbee2MQTT Adaptive Lighting targets.
 * `blueprint_snippets.yaml` - Lighting blueprint to-dos and snippets.
