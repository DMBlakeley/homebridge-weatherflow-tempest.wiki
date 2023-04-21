Additional functionality was added to the homebridge-weatherflow-tempest plugin with v2.1.x through the use of Homekit Occupancy Sensors. These sensors included:

* barometric_pressure
* precip (rate)
* precip_accum_local_day
* solar_radiation
* uv (index)
* wind_direction

In addition, a trip limit can be set for each of the sensors and the Tempest battery level has been added to `air_temperature` sensor. Recommended values are provided in the `Setup and Parameters` section found on the plugin home page.

The additional sensors and values can be viewed in the Hombridge Accessories page:

<img width="1200" alt="homebridge" src="https://user-images.githubusercontent.com/29609206/233689892-f83ea04f-497b-4b06-adc6-4c5b263f9bcb.png">

<br>
<br>
It is unfortunate that Homekit does not provide for a generic sensor which would display value and status easily. The use of `Occupancy Sensors` allowed this information to be exposed in Homekit but viewing the current value requires a couple of additional steps as shown in the following series of screen shots.

<img width="1200" alt="occupancy" src="https://user-images.githubusercontent.com/29609206/233691479-c17a3796-ac5d-4bcb-9655-df15eb4b732f.gif">

<br>
<br>
Similarly, battery level is viewed by selecting the `air_temperature` sensor as shown below in the series of screen shots.

<img width="720" alt="occupancy" src="https://user-images.githubusercontent.com/29609206/233691541-a21da6c4-c4ed-4d7c-a3d9-569b093ab0ed.gif">


