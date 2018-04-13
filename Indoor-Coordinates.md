Indoor coordinates (latitude, longitude) for beacons

To obtain the latitude and longitude of the beacons we need a reference position measured with the highest possible accuracy. For this purpose we averaged outdoor GPS measurements over 10 minutes on our terrace using a HTC U11 with the App [GPSLogger](https://play.google.com/store/apps/details?id=com.mendhak.gpslogger).

Next we need to calculate the bearing of the building using multiple coordinates from Google Maps along the building edge. For each pair of locations we can calculate the angle using the `getAngleTo` method from [Location class](https://github.com/neXenio/BLE-Indoor-Positioning/blob/bb48bd83cc42b1bc9816e26eaaaf33f94cc6874a/BLE%20Indoor%20Positioning/src/main/java/com/nexenio/bleindoorpositioning/location/Location.java).

Next we can calculate the location of the first beacon using the distance to the reference location and the bearing of the building. To accurately measure the distance between the beacons you could use the [MVPower Laser Distance Meter](https://www.amazon.de/dp/B017QUGJ1K/ref=cm_sw_em_r_mt_dp_U_To1ZAbMKWQS4P) with a deviation of 2 millimeters. Now we can use the relative measured distance and the bearing of the building to calculate the locations of the beacons using the method `getShiftedLocation` from the [Location class](https://github.com/neXenio/BLE-Indoor-Positioning/blob/bb48bd83cc42b1bc9816e26eaaaf33f94cc6874a/BLE%20Indoor%20Positioning/src/main/java/com/nexenio/bleindoorpositioning/location/Location.java). We assume that the relative distance between beacons is the most important for accuracy.

[[/images/indoor-coordinates/Indoor-Coordinates.png]]
