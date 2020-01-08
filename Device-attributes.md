This page attempts to define as much as we can tell about the Attributes that are presented to Home Assistant (HA) when it reads the State of an Entity using this integration.

Where possible we will identify features that originate from the vendor api, and differentiate them from features we have built into this integration.

Attribute Name | Type | Example | Characteristics
--- | --- | --- | ---
hvac_modes | | heat,auto,off | 
current_temperature | | 24 | Current measurement from whichever probe is declared as `heating_target` - should be identical value to either `floor_temparature` or `air_temperature`
min_temp | | 18 | This is set at installation as the `Heating Limits` and is either based on presets (Wood, Tile, Laminate etc) or User Defined. It does not vary during operation
max_temp | | 27 | see min_temp
target_temp_step | |  0.5
temperature | |  21 | target temperature currently determined by whichever `run_mode` is active
hvac_action | |  heating
preset_mode | |  home
preset_modes | |  away,home,boost
floor_temperature | |  24 | Current measurement from Floor probe wired between device and heating element
air_temperature | |  21.5 | Current measurement from Air probe contained inside device 
away_temperature | |  18
comfort_temperature | |  21
cost | |  0.00
energy | |  12.13
fixed_temperature | |  25.5
override_temperature | |  25 | Value set during current or most recent override
override_duration_mins | |  0 | duration (set or remaining?) when `run_mode` is `override`
sleep_temperature | |  18
run_mode | |  prog | `prog`, `override`, ... ?
room_mode | |  prog
heating_target | |  floor | should be either `air` or `floor` depending on the `Heating target` option chosen in the `Heating preference` box of Room Settings in the web interface
friendly_name | |  Kitchen
supported_features | |  17

NB: the order of this table is the order in which they are presented in the 'States' tab (hassio/developer-tools/state). _Do we have any control over this order?_

## Climate Entity docs

For reference please see the [Climate Entity in the HA developer docs](https://developers.home-assistant.io/docs/en/entity_climate.html) for a list of all the Properties and Methods expected or available for entities in the Climate domain.
