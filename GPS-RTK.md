
For the outdoor agricultural application it becomes important to have high precision GPS data. This allows for localization in a global frame (or a local frame which can be a base station). GPS eliminates the need for having markers or other sophisticated hardware for localization and navigation. 

There are certain limitations to the GPS such as it is limited to outdoor environments. Off the shelf GPS chips aren’t very useful due to their limited accuracy and high noise. There is an easy yet very effective solution for having centimeter level accuracy GPS. Using an additional chip configured as `Base station` that communicates with the `rover` (drone) we can get up to 1cm precise position. The base station transmits the GPS correction data to the rover (maximum range is few Kms). This is the concept behind [RTK GPS](https://en.wikipedia.org/wiki/Real-time_kinematic).

A cheap GPS RTK kit is `NavSpark NS-HP-GL : GPS/GLONASS RTK RECEIVER`. The cost is $80 per chip and we will need two of these, each for rover and base. Refer [here](http://navspark.mybigcommerce.com/ns-hp-gl-gps-glonass-rtk-receiver/) for more details.

>Maximum frequency at which the data can be retrieved (in the desired configuration mode) is 10hz. For high speeds of rover, this might be an issue. For simplicity we can assume the quadrotor flies at low speeds.

>GPS accuracy also depends on satellite visibility. For indoor applications or occluded environments, dependency on GPS alone is troublesome. IMU is used for getting state information and the data from both the sensors is fused.

In our results, we were able to attain up to 10cm level precision with a set of two chips and passive [antennas](http://navspark.mybigcommerce.com/high-precision-antenna/). For the experiment we marked a square of side 20m using a measuring tape. After setting up the base station, we moved the rover around on the square while collecting displacement information. 

The chips seem promising and can be easily integrated with radio transceivers for wireless transmission of correction data. They are also compatible with [Pixhawk](http://pixhawk.org/) and other flight controller units.

