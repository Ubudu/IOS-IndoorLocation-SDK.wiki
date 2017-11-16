### Location authorization (required)

Since iOS 8.0 it is required to add an entry to the _Info.plist_ file that indicates wich location authorization is required by your app:

- To use the "**Always**" mode add the `NSLocationAlwaysUsageDescription` key.
- To use the "**When In Use**" mode then add the `NSLocationWhenInUseUsageDescription` key.

The Indoor Location SDK can work with both mode as it based on iBeacon ranging, which is basically a foreground only feature.

![illustration_entry](https://github.com/Ubudu/IOS-SDK/blob/master/__media-files/images/location_authorization_info_plist_key.png?raw=true)

You also need to call the corresponding CoreLocation method **before** starting the Ubudu Indoor Location manager.

* **When In Use** mode: `[[[CLLocationManager alloc] init] requestWhenInUseAuthorization];`
* **Always** mode: `[[[CLLocationManager alloc] init] requestAlwaysAuthorization];`

See [Apple CoreLocation documentation](https://developer.apple.com/library/ios/documentation/CoreLocation/Reference/CLLocationManager_Class/index.html#//apple_ref/doc/uid/TP40007125-CH3-SW62) for more details.