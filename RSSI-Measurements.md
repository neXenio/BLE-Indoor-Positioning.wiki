## Setup

We've measured on a terrace (6th floor) in Berlin Mitte at around 5pm. The weather was cloudy, 2°-5°C with a humidity of about 85%. The Beacon has been attached to a cardboard box about 1 meter above the floor, facing towards the devices _(circle 1)_. The devices have been placed on foam cubes at the same height, facing towards the beacon _(circle 2)_.

[[/images/rssi-measurements/photo_setup_01_small.jpg]]

### Beacon

We've advertised iBeacon frames using the [BlueBeacon Maxi](https://www.blueupbeacons.com/index.php?page=maxi)  from BlueUp at in interval of 100 ms with the radio Tx power set to +- 0 dBm.

* Hardware revision: 2.0
* Firmware revision: 5.12
* Software revision: S110-v.8.0.0
* Radio Version: 4.0 Bluetooth Smart (Bluetooth Low Energy)
* Radio Frequency: 2.402 to 2.480 GHz
* Radio Module: Nordic SoC nRF51822 (MCU and transceiver)
* Antenna: Printed meandered planar F-antenna

### Devices

We've used Android devices from 4 different manufacturers:

* Google Pixel (Android P, DP 1)
* Samsung Galaxy S8 (Android O, 8.0.0)
* HTC U11 (Android O, 8.0.0)
* BlackBerry KEYone (Android N, 7.1.1)

All devices were unlocked, purchased in Germany, had WiFi disabled and only the BLE Indoor Positioning App ([f30e55e](https://github.com/neXenio/BLE-Indoor-Positioning/tree/f30e55e754e4c3fc1e84133d518a03a20467186b)) running.

## Results

We measured with all devices listed above at each distance for at least 60 seconds to make sure that no temporary spikes are affecting the results.

### Mean RSSI

We calculated the [mean][calculate-mean-source] RSSI (using the [MeanFilter][mean-filter-source]) with a sliding window of 3 seconds.

[[/images/rssi-measurements/chart_mean_rssi_deviation.png]]

[[/images/rssi-measurements/chart_mean_rssi_trend_deviation.png]]

### RSSI Standard Deviation

We calculated the RSSI [variance][calculate-variance-source] with a sliding window of 10 seconds and extracted the standard deviation from it.

[[/images/rssi-measurements/chart_deviation_rssi.png]]

[[/images/rssi-measurements/chart_deviation_rssi_trend.png]]

[mean-filter-source]: https://github.com/neXenio/BLE-Indoor-Positioning/blob/f30e55e754e4c3fc1e84133d518a03a20467186b/BLE%20Indoor%20Positioning/src/main/java/com/nexenio/bleindoorpositioning/ble/beacon/signal/MeanFilter.java

[calculate-mean-source]: https://github.com/neXenio/BLE-Indoor-Positioning/blob/f30e55e754e4c3fc1e84133d518a03a20467186b/BLE%20Indoor%20Positioning/src/main/java/com/nexenio/bleindoorpositioning/ble/advertising/AdvertisingPacketUtil.java#L33

[calculate-variance-source]: https://github.com/neXenio/BLE-Indoor-Positioning/blob/f30e55e754e4c3fc1e84133d518a03a20467186b/BLE%20Indoor%20Positioning/src/main/java/com/nexenio/bleindoorpositioning/ble/advertising/AdvertisingPacketUtil.java#L41