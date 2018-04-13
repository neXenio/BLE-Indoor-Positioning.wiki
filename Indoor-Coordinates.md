To obtain the latitude and longitude of the beacons you could use an outdoor reference position measured with the highest possible accuracy. For this purpose you could average outdoor GPS measurements over a larger time frame with an app like [GPSLogger](https://play.google.com/store/apps/details?id=com.mendhak.gpslogger).

Next you have to calculate the bearing of the building using multiple coordinates from Google Maps along the building edge. For each pair of locations we can calculate the angle using the `getAngleTo` method from [Location class](https://github.com/neXenio/BLE-Indoor-Positioning/blob/bb48bd83cc42b1bc9816e26eaaaf33f94cc6874a/BLE%20Indoor%20Positioning/src/main/java/com/nexenio/bleindoorpositioning/location/Location.java).

Now it is possible to calculate the location of the first beacon using the distance to the reference location and the bearing of the building. To accurately measure the distance between the beacons you could use the [MVPower Laser Distance Meter](https://www.amazon.de/dp/B017QUGJ1K/ref=cm_sw_em_r_mt_dp_U_To1ZAbMKWQS4P) with a deviation of 2 millimeters. Now you can use the measured distance and the bearing of the building to calculate the locations of the beacons using the method `getShiftedLocation` from the [Location class](https://github.com/neXenio/BLE-Indoor-Positioning/blob/bb48bd83cc42b1bc9816e26eaaaf33f94cc6874a/BLE%20Indoor%20Positioning/src/main/java/com/nexenio/bleindoorpositioning/location/Location.java).

More beacons can be measured and calculated based on the already determined beacons. With the help of square angles and the Pythagorean theorem you can easily calculate distances and angles to other beacons. We assume that the relative distance between beacons is the most important for accuracy.

## Example Calculation

[[/images/indoor-coordinates/Indoor-Coordinates.png]]

In this example the outdoor location measurement is averaged over 10 minutes using a HTC U11 and a laser to measure distances.

`Location measurement = new Location(52.512292, 13.3909021);` <br />
`Location beacon = measurement.getShiftedLocation(13.435, 353.84);`
