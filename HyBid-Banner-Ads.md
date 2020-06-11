Banner Ads will be rendered using the **HyBid SDK**.

Please see the enclosed example app for details on how to use this feature.

A simple Banner example is implemented in `BannerViewController.m` for **Objective-C** and in `BannerViewController.swift` for **Swift** using `VWAdvertView`.

A simple MRect example is implemented in `MRectViewController.m` for **Objective-C** and in `MRectViewController.swift` for **Swift** using `HyBidAdView`.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard

## Create a VWAdvertView

1. Import **`HyBid`** into your class.

**Swift:**
```swift
import HyBid
```

**Objective-C:**
```objective-c
#import <HyBid/HyBid.h>
```

2. Create a **`VWAdvertView`** property and initialize it. _(For the sake of simplicity, we use Interface Builder. You can also create the **`VWAdvertView`** property programmatically.)_

**Swift:**
```swift
@IBOutlet weak var bannerAdView: VWAdvertView!
```

**Objective-C:**
```objective-c
@property (weak, nonatomic) IBOutlet VWAdvertView *bannerAdView;
```

**IMPORTANT NOTE**
- `VWAdSize` supports different sizes such askVWAdSizeBanner and kVWAdSizeMediumRectangle. For the full list check the `VWAdSize.h` file. 

## Requesting and displaying the ad

Use the **`load`** method to request an Ad by, passing your **`Ad Zone ID`** and also a `VWAdRequest` that you've initialised with a `VWContentCategory`. Make sure to register your view controller as the **`bannerAdView`**'s delegate (**`VWAdvertViewDelegate`**).

You can narrow down the ad by specifying `contentCategoryID` when requesting an ad. Check the `VWContentCategory.h` for the full list of categories. 

**Swift:**
```swift
bannerAdView.delegate = self
bannerAdView.adSize = kVWAdSizeBanner
let adRequest = VWAdRequest(contentCategoryID: .artsAndEntertainment)
bannerAdView.loadRequest(withZoneID: "<YOUR AD ZONE ID HERE>", andWith: adRequest)
```

**Objective-C:**
```objective-c
self.bannerAdView.delegate = self;
self.bannerAdView.adSize = kVWAdSizeBanner;
VWAdRequest* adRequest = [VWAdRequest requestWithContentCategoryID:VWContentCategoryNewsAndInformation];
[self.bannerAdView loadRequestWithZoneID:@"<YOUR AD ZONE ID HERE>" andWithRequest: adRequest];
```

**Swift:**
```swift
extension ViewController : VWAdvertViewDelegate
{
    func advertViewDidReceiveAd(_ adView: VWAdvertView) {
        print("Banner Ad View did load:")
    }
    
    func advertView(_ adView: VWAdvertView, didFailToReceiveAdWithError error: Error?) {
        print("Banner Ad View did fail with error: ", error?.localizedDescription ?? "Generic Error")
    }
    
}
```

**Objective-C:**
```objective-c
#pragma mark - VWAdvertViewDelegate

- (void)advertViewDidReceiveAd:(nonnull VWAdvertView *)adView {
    NSLog(@"Banner Ad View did load:");
}

- (void)advertView:(nonnull VWAdvertView *)adView didFailToReceiveAdWithError:(nullable NSError *)error {
    NSLog(@"Banner Ad View did fail with error: %@",error.localizedDescription);
}

```