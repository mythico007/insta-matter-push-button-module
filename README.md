# INSTA Matter Push Button Module

A Home Assistant Blueprint for automating the **INSTA Matter Push Button Module**.

This blueprint supports Matter push button modules manufactured by INSTA GmbH and used in products from:

- [INSTA](https://www.insta.de/matter)
- [JUNG](https://www.jung-group.com/de-DE/Produkte/Loesungen/Matter-Taster/)
- [SMATTEX](https://smattex.de/collections/schalter)
- Gira

It allows you to assign custom Home Assistant actions to individual button presses, multiple presses, and long-press events.

## Features

### Button Actions

Each of the four buttons supports:

- Single press
- Double press
- Triple press
- Long press (initial action)
- Long press (repeated actions)
- Long press release

All actions can be configured independently for each button.

### Long-Press Repeat Modes

Three configurable repeat modes are available for each button:

| Mode | Description |
|------|-------------|
| Fixed Count | Repeats the configured number of times. |
| Until Release | Repeats until the button is released or the safety timeout is reached. |
| Until Release (Limited) | Repeats until the button is released, the maximum repetition count is reached, or the safety timeout expires. |

The repeat mode can be selected independently for each button.

**Default:** Fixed Count

This preserves the original repeat behavior for existing automations.

### Configurable Repeat Settings

Each button provides individual settings for:

- Repeat mode
- Repeat delay (100–1000 ms)
- Maximum repetition count (2–100)
- Initial long-press action
- Repeated long-press actions
- Long-release action

The default repeat delay is 500 ms.

The default maximum repetition count is 20.

### Safety Timeout

A configurable safety timeout prevents endless repetitions if a Matter long-release event is lost.

- Default: 60 seconds
- Minimum: 5 seconds
- Maximum: 300 seconds

The safety timeout applies to both release-based repeat modes.

The Fixed Count mode continues to use the configured maximum repetition count.

The timeout is evaluated between repetitions and does not interrupt an already running action.

### Improved Matter Event Handling

Matter devices may temporarily become unavailable during:

- Matter Server updates
- Matter Server restarts
- Device reconnections
- Network interruptions

Such state transitions can cause previously processed button events to be triggered again.

The blueprint provides configurable state filters to reduce unintended actions.

By default, transitions from or to the following states are ignored:

- `unavailable`
- `unknown`

These filters can be customized in the blueprint configuration.

Additionally, button event types are evaluated directly from the triggering state change using `trigger.to_state`.

This avoids relying on potentially outdated entity states.

### Improved Long-Press State Management

The blueprint uses a Home Assistant `input_boolean` helper to track long-press activity.

The helper is automatically reset:

- When processing a new valid button event
- When a repeat sequence finishes normally
- When a long-release event is received
- When Home Assistant starts

This reduces the risk of stale long-press states interfering with subsequent button actions.

The automation uses `mode: restart`, meaning a new button event interrupts any currently running repeat sequence.

## Switch Layout

The physical button layout is:

| 1 | 3 |
|---|---|
| 2 | 4 |

Each button can be configured independently.

## Requirements

- Home Assistant Core 2025.5.0 or newer
- INSTA Matter Push Button Module or compatible device
- Matter integration configured in Home Assistant
- Four Matter button event entities
- One Home Assistant `input_boolean` helper

The declared minimum Home Assistant version is 2025.5.0.

Compatibility of the complete extended blueprint with every Home Assistant release has not been independently verified.

## Installation

1. Download `insta-matter-push-button-module.yaml`.
2. Copy the file to:

   `/config/blueprints/automation/mythico007/`

3. Open Home Assistant.
4. Navigate to **Settings → Automations & Scenes → Blueprints**.
5. Reload the blueprints if necessary.
6. Create a new automation using the blueprint.

If updating an existing installation, back up the previous blueprint before replacing it.

## Configuration

### 1. Select Button Entities

Assign the four Matter event entities to the corresponding button inputs.

### 2. Configure Button Actions

Define the desired Home Assistant actions for each supported button event.

For example:

- Single press: Turn on a light
- Double press: Turn off a light
- Triple press: Activate a scene
- Long press: Increase brightness
- Long release: Execute a final action

### 3. Configure Long-Press Behavior

For each button, select one of the three repeat modes.

Configure the repeat delay and maximum repetition count as needed.

For continuous dimming, the Until Release mode is generally the most suitable option.

### 4. Configure the Safety Timeout

Set the maximum allowed duration for release-based long-press repetitions.

A timeout of 60 seconds is recommended as a starting point.

### 5. Configure the Long-Press Helper

Create an `input_boolean` helper in Home Assistant and assign it to the blueprint.

The helper is shared by all four buttons.

## Important Limitations

### Shared Long-Press State

All four buttons share one long-press helper.

Simultaneous independent long-press operations are therefore not supported.

A new button event interrupts the currently running automation.

### Matter Event Reliability

The blueprint depends on Matter button events being delivered correctly.

Lost or delayed events may affect long-press behavior.

The state filters and safety timeout reduce the impact of such situations but cannot guarantee that every unexpected event is prevented.

### Repeat Timeout

The safety timeout is checked between repeat cycles.

A currently executing Home Assistant action is not forcibly terminated when the timeout expires.

### Automation Reloads

Reloading automations during an active long press may interrupt the repeat sequence.

The helper is reset on the next valid button event or Home Assistant startup.

## Troubleshooting

### Unexpected Actions After Matter Server Restart

Check the following:

1. Verify that `ignored_from_states` includes `unavailable` and `unknown`.
2. Verify that `ignored_to_states` includes `unavailable` and `unknown`.
3. Check the automation trace for the triggering event.
4. Verify that the event timestamp actually changed.

### Long-Press Actions Do Not Stop

Check whether the Matter device sends a `long_release` event.

Also verify the configured safety timeout.

### Button Actions Are Not Executed

Check:

1. Matter device connectivity
2. Button event entities
3. Automation traces
4. Long-press helper state
5. Configured actions

## Changelog

### Improvements

- Added configurable filters for previous and subsequent states.
- Improved event handling using `trigger.to_state`.
- Improved long-press helper state management.
- Added automatic helper reset on Home Assistant startup.
- Added individual long-press repeat modes for all four buttons.
- Added configurable safety timeout for release-based modes.
- Improved validation of button event state changes.

### Compatibility

- Existing button action inputs remain supported.
- Existing repeat delay settings remain unchanged.
- Existing maximum repetition settings remain unchanged.
- Fixed Count remains the default repeat mode.

