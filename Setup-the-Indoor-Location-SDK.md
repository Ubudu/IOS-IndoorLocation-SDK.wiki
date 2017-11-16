## Setup the Indoor Location SDK

First of all you need a configured map. To create and configure a map go on the [ubudu Manager](https://manager.ubudu.com/) 

- Select a venue into **Venues & indoor maps**.
- Click on the **Maps** button and click **Add**.

Then once the map properties are configured, the manager provide you the unique key of the map.

- Import the header in your view controller `#import <UbuduIndoorLocation/UbuduIndoorLocation.h>`
- Instanciate an `UBUIndoorLocationManager` object.
- Implement the protocol `UBUIndoorLocationManagerDelegate` in your view controller.
- Finally call `startWithCompletionBlock ` on your indoor position manager to start receiving position updates. 

A `stop` method exists as well, don't forget to call it when you don't need the position inside the venue anymore.

Here is an example on how to initialize and start the SDK:

```
- (void)setupLocationManager
{
    NSString *namespace = @"some namespace";
    
    UBUIndoorLocationConfiguration *ilConfig = [[UBUIndoorLocationConfiguration alloc] initWithAppNamespace:namespace];
    ilConfig.motionFiltering = YES;
    ilConfig.updateHeading = YES;
        
    self.locationManager.configuration = ilConfig;
    [self.locationManager startWithCompletionBlock:^(NSError *error) {
        
        if(error != nil) {
            NSLog(@"Error while loading application for namespace");
            return;
        }
        NSLog(@"location manager started");
    }];
}

```