Interstitial Ads will be rendered using the **HyBid SDK**.

An interstitial example is implemented in `InterstitialViewController.h/m` for **Objective-C** and in `BannerViewController.swift` for **Swift**.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard

## Create and initialize a HyBidInterstitialAd

1. Import **`HyBid`** into your class.

**Swift:**
```swift
import HyBid
```

**Objective-C:**
```objective-c
#import <HyBid/HyBid.h>
```

2. Create a **`HyBidInterstitialAd`** property and initialize it by passing your **`Ad Zone ID`** and also your registered view controller as the **`interstitialAd`**'s delegate (**`HyBidInterstitialAdDelegate`**).

**Swift:**
```swift
var interstitialAd : HyBidInterstitialAd!
self.interstitialAd = HyBidInterstitialAd(zoneID: <YOUR AD ZONE ID HERE>, andWith: self)
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) HyBidInterstitialAd *interstitialAd;
self.interstitialAd = [[HyBidInterstitialAd alloc] initWithZoneID:<YOUR AD ZONE ID HERE> andWithDelegate:self];
```

## Requesting and displaying the ad

1. Use the **`load`** method to request an Ad.

**Swift:**
```swift
self.interstitialAd.load()
```

**Objective-C:**
```objective-c
[self.interstitialAd load];
```

**Swift:**
```swift
extension ViewController : HyBidInterstitialAdDelegate
{
    func interstitialDidLoad()
    {
        print("Interstitial did load:")
        self.interstitialAd.show()

     // or alternatively you can show the interstitial ad from the specified view controller
       self.interstitial.show(from: viewController)
    }

    func interstitialDidFailWithError(_ error: Error!)
    {
        print("Interstitial did fail with error: \(error.localizedDescription)")
    }
    
    func interstitialDidTrackClick()
    {
        print("Interstitial did track click:")
    }
    
    func interstitialDidTrackImpression()
    {
        print("Interstitial did track impression:")
    }
    
    func interstitialDidDismiss()
    {
        print("Interstitial did dismiss:")
    }
}
```

**Objective-C:**
```objective-c
#pragma mark - HyBidInterstitialAdDelegate

- (void)interstitialDidLoad
{
    NSLog(@"Interstitial did load");
    [self.interstitialAd show];

// or alternatively you can show the interstitial ad from the specified view controller
    [self.interstitialAd showFromViewController:viewController];
}

- (void)interstitialDidFailWithError:(NSError *)error
{
    NSLog(@"Interstitial did fail with error: %@",error.localizedDescription);
}

- (void)interstitialDidTrackClick
{
    NSLog(@"Interstitial did track click");
}

- (void)interstitialDidTrackImpression
{
    NSLog(@"Interstitial did track impression");
}

- (void)interstitialDidDismiss
{
    NSLog(@"Interstitial did dismiss");
}
```

> _If you don't want to show the ad right away after being loaded, you can use the **`isReady`** property that returns a `BOOL` stating if the ad has been loaded and is ready to be displayed._

Once the ad is loaded successfully from the server, the **`HyBidInterstitialAd`** will render it and notify when it's ready via the **`interstitialDidLoad`** callback. Any error during fetch or rendering will be received via the **`interstitialDidFailWithError`** callback.

**`interstitialDidTrackClick`**, **`interstitialDidTrackImpression`** **`interstitialDidDismiss`** and just notify of clicks, impressions and dismissal of the Interstitial. No code needs to be added there. Use those callbacks in case you want to hide the ad after click or some similar use case.

***