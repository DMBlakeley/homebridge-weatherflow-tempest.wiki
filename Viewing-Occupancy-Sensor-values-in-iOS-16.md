Additional functionality was added to the homebridge-weatherflow-tempest plugin through the use of Homekit Occupancy Sensors. These sensors included:

* barometric_pressure
* precip (rate)
* precip_accum_local_day
* solar_radiation
* uv (index)
* wind_direction

In addition, a trip limit could be set for each of the sensors when configured.

It is unfortunate that Homekit does not provide for a generic sensor which would display value and status easily. The use of Occupancy Sensors allowed this information to be exposed in Homekit but viewing the current value requires a couple of additional steps.

