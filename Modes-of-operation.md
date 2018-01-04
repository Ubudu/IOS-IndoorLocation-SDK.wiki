Ubudu SDK provides 2 different types of operation modes.

#### BLE mode

Default mode. In this mode, the IL SDK provides best possible position in terms of accuracy based on BLE RSSI signals from received from beacons. This mode can be also supported by additional sensors and use them to improve the position accuracy (like motion or GPS).

#### BLE Attractor mode
In this mode the position points are limited only to the closest navigable point of each beacon. The position will be updated only if the strongest detected beacon is stronger from the second strongest beacon by a fixed number of dBm. Below is an example of how to set the attractor mode of operation.

```
UBUIndoorLocationConfiguration *config = [[UBUIndoorLocationConfiguration alloc] initWithAppNamespace:namespace];
config.localizationMode = kBLEAttractorMode;
locationManager.configuration = config;
```

`UBUIndoorLocationConfiguration` has 2 additional properties which might be used to customize attractor mode:

```
/**
 * The desired overhead of the strongest beacon for attractor mode.
 * Beacon must be strongest on the list but also stronger enough from the second strongest beacon
 * for its position to become the new position update.
 */
@property (nonatomic) NSInteger   attractorRssiDifferenceTreshold;

/**
 * Number of checks of the rssi difference between strongest beacon and second strongest beacon
 * before accepting the new position
 */
@property (nonatomic) NSInteger   attractorChecksCount;
```

Note: Mode of operation can be changed any time without any need to restart the SDK. Thanks to that this feature can be used e.g. to switch to best mode after entering some specific zones (defined in Ubudu manager platform) of the venue etc.