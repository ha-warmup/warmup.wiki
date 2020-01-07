This page attempts to define as much as we can tell about the Attributes that are presented to Home Assistant (HA) when it reads the State of an Entity using this integration.

Where possible we will identify features that originate from the vendor api, and differentiate them from features we have built into this integration.

Attribute Name | Type | Example | Characteristics
--- | --- | --- | ---
hvac_modes | | heat,auto,off | 
current_temperature | | 24
min_temp | | 18
max_temp | | 27
target_temp_step | |  0.5
temperature | |  21
hvac_action | |  heating
preset_mode | |  home
preset_modes | |  away,home,boost
floor_temperature | |  24
air_temperature | |  21.5
away_temperature | |  18
comfort_temperature | |  21
cost | |  0.00
energy | |  12.13
fixed_temperature | |  25.5
override_temperature | |  25
override_duration_mins | |  0
sleep_temperature | |  18
run_mode | |  prog
room_mode | |  prog
heating_target | |  floor | should be either `air` or `floor` depending on the `Heating target` option chosen in the `Heating preference` box of Room Settings in the web interface
friendly_name | |  Kitchen
supported_features | |  17

## Climate Entity docs

For reference please see the [Climate Entity in the HA developer docs](https://developers.home-assistant.io/docs/en/entity_climate.html) for a list of all the Properties and Methods expected or available for entities in the Climate domain.
