Additional functionality was added to the homebridge-weatherflow-tempest plugin with v2.1.x through the use of Homekit Occupancy Sensors. These sensors included:

* barometric_pressure
* precip (rate)
* precip_accum_local_day
* solar_radiation
* uv (index)
* wind_direction

In addition, a trip limit can be set for each of the sensors when configured. Recommended values are provided in the `Setup and Parameters` section found on the plugin home page.

It is unfortunate that Homekit does not provide for a generic sensor which would display value and status easily. The use of `Occupancy Sensors` allowed this information to be exposed in Homekit but viewing the current value requires a couple of additional steps as shown in the following series of screen shots.

![iOS16 Screenshots](https://github.com/DMBlakeley/homebridge-weatherflow-tempest/blob/master/screenshots/occupancy.gif)

Similarly, battery level also needs a couple of additional steps to view as shown in the following series of screen shots.

![iOS16 Screenshots](https://github.com/DMBlakeley/homebridge-weatherflow-tempest/blob/master/screenshots/battery.gif)