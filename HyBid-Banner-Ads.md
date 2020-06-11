Banner Ads will be rendered using the **HyBid SDK**.

Please see the enclosed example app for details on how to use this feature.

A simple Banner example is implemented in `BannerViewController.h/m` for **Objective-C** and in `BannerViewController.swift` for **Swift**.

A simple MRect example is implemented in `MRectViewController.h/m` for **Objective-C** and in `MRectViewController.swift` for **Swift**.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard

## Create a HyBidAdView

1. Import **`HyBid`** into your class.

**Swift:**
```swift
import HyBid
```

**Objective-C:**
```objective-c
#import <HyBid/HyBid.h>
```

2. Create a **`HyBidAdView`** property and initialize it. _(For the sake of simplicity, we use Interface Builder. You can also create the **`HyBidAdView`** property programmatically.)_

**IMPORTANT NOTES**
- If you create this property via Interface Builder, make sure to set the `adSize` property **before you request the ad**.
- If you create this property via programmatically, you can set the `adSize` property **at the initialization step**.
- `HyBidAdSize` supports different sizes such as(SIZE_320x50, SIZE_300x250, SIZE_728x90, etc.) For the full list check the `HyBidAdSize.h` file. _(For the sake of simplicity, we use SIZE320x50.)_

**Swift:**
```swift
// Interface Builder

@IBOutlet weak var bannerAdView: HyBidAdView!
//....
//...
self.bannerAdView.adSize = HyBidAdSize.size_320x50
//...
//....

// Programmatically

var bannerAdView = HyBidAdView(size: HyBidAdSize.size_320x50)
```

**Objective-C:**
```objective-c

// Interface Builder

@property (weak, nonatomic) IBOutlet HyBidAdView *bannerAdView;
//....
//...
self.bannerAdView.adSize = HyBidAdSize.SIZE_320x50
//...
//....

// Programmatically

@property (nonatomic, strong) HyBidAdView *bannerAdView;
//....
//...
self.bannerAdView = [[HyBidAdView alloc] initWithSize:HyBidAdSize.SIZE_320x50];
//...
//....
```

## Requesting and displaying the ad

Use the **`load`** method to request an Ad by, passing your **`Ad Zone ID`** and also your registered view controller as the **`bannerAdView`**'s delegate (**`HyBidAdViewDelegate`**).

**Swift:**
```swift
self.bannerAdView.load(withZoneID: <YOUR AD ZONE ID HERE>, andWith: self)
```

**Objective-C:**
```objective-c
[self.bannerAdView loadWithZoneID:<YOUR AD ZONE ID HERE> andWithDelegate:self];
```

**Swift:**
```swift
extension ViewController : HyBidAdViewDelegate
{
    func adViewDidLoad(_ adView: HyBidAdView!)
    {
        print("Banner Ad View did load:")
        adView.show()
    }
    
    func adView(_ adView: HyBidAdView!, didFailWithError error: Error!)
    {
        print("Banner Ad View did fail with error: \(error.localizedDescription)")
    }
    
    func adViewDidTrackClick(_ adView: HyBidAdView!)
    {
        print("Banner Ad View did track click:")
    }
    
    func adViewDidTrackImpression(_ adView: HyBidAdView!) 
    {
        print("Banner Ad View did track impression:")
    }
}
```

**Objective-C:**
```objective-c
#pragma mark - HyBidAdViewDelegate

- (void)adViewDidLoad:(HyBidAdView *)adView
{
    NSLog(@"Banner Ad View did load:");
    [adView show];
}

- (void)adView:(HyBidAdView *)adView didFailWithError:(NSError *)error
{
    NSLog(@"Banner Ad View did fail with error: %@",error.localizedDescription);
}

- (void)adViewDidTrackClick:(HyBidAdView *)adView
{
    NSLog(@"Banner Ad View did track click:");
}

- (void)adViewDidTrackImpression:(HyBidAdView *)adView
{
    NSLog(@"Banner Ad View did track impression:");
}
```

Once the ad is loaded successfully from the server, the **`HyBidBannerAdView`** will render it and notify when it's ready via the **`adViewDidLoad`** callback. Any error during fetch or rendering will be received via the **`adViewDidFailWithError`** callback.

**`adViewDidTrackImpression`** and **`adViewDidTrackClick`** just notify of clicks and impressions. No code needs to be added there. Use those callbacks in case you want to hide the ad after click or some similar use case.