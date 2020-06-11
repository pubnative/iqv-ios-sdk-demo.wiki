Video Interstitial Ads will be rendered using the **HyBid SDK**.

A video example is implemented in `VideoInterstitialViewController.h/m` for **Objective-C** and in `VideoInterstitialViewController.swift` for **Swift**.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard

## Create and initialize a VWInterstitialVideoAd

1. Import **`HyBid`** into your class.

**Swift:**
```swift
import HyBid
```

**Objective-C:**
```objective-c
#import <HyBid/HyBid.h>
```

2. Create a **`VWInterstitialVideoAd`** property and conform it to the **`VWInterstitialVideoAdDelegate`**.

**Swift:**
```swift
var videoInterstitial : VWInterstitialVideoAd?
videoInterstitial = VWInterstitialVideoAd()
videoInterstitial?.allowAudioOnStart = true
videoInterstitial?.allowAutoPlay = true
videoInterstitial?.delegate = self
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) VWInterstitialVideoAd *videoInterstitialAd;
self.videoInterstitialAd = [VWInterstitialVideoAd new];
self.videoInterstitialAd.allowAutoPlay = YES;
self.videoInterstitialAd.allowAudioOnStart = YES;
self.videoInterstitialAd.delegate = self;
```

## Requesting and displaying the ad

Use the **`loadRequest`** method to request an Ad by, passing your **`Ad Zone ID`** and also a `VWVideoAdRequest` that you've initialised with a `VWContentCategory`.

You can narrow down an ad by specifying contentCategoryID when requesting an ad. Check the `VWContentCategory.h` for the full list of categories. 

**Swift:**
```swift
let adRequest = VWVideoAdRequest(contentCategoryID: VWContentCategory.newsAndInformation)
adRequest.minDuration = 10
adRequest.maxDuration = 90
videoInterstitial?.loadRequest(withZoneID: "6", andWith: adRequest)
```

**Objective-C:**
```objective-c
VWVideoAdRequest * adRequest = [VWVideoAdRequest requestWithContentCategoryIDs:@[@(VWContentCategoryPets), @(VWContentCategoryMusic), @(VWContentCategorySports)]];
adRequest.minDuration = @(10);
adRequest.maxDuration = @(90);
[self.videoInterstitialAd loadRequestWithZoneID:@"6" andWithRequest:adRequest];
```

**Swift:**
```swift
extension ViewController : VWInterstitialVideoAdDelegate
{
     func interstitialVideoAdReceive(_ interstitialVideoAd: VWInterstitialVideoAd) {
        print("Video Interstitial did load")
        interstitialVideoAd.present(from: self)
    }
    
    func interstitialVideoAd(_ interstitialVideoAd: VWInterstitialVideoAd, didFailToReceiveAdWithError error: Error?) {
        print("Video Interstitial did fail with error: ",error?.localizedDescription)
    }
      
    func interstitialVideoAdWillPresent(_ interstitialVideoAd: VWInterstitialVideoAd) {
        print("Video Interstitial will present")
    }
      
    func interstitialVideoAdWillDismiss(_ interstitialVideoAd: VWInterstitialVideoAd) {
        print("Video Interstitial will dismiss")
    }
      
    func interstitialVideoAdDidDismiss(_ interstitialVideoAd: VWInterstitialVideoAd) {
        print("Video Interstitial did dismiss")
    }
}
```

**Objective-C:**
```objective-c
#pragma mark - VWInterstitialVideoAdDelegate

- (void)interstitialVideoAdReceiveAd:(VWInterstitialVideoAd *)interstitialVideoAd {
    NSLog(@"Video Interstitial Ad did load:");
    [interstitialVideoAd presentFromViewController:self];
}

- (void)interstitialVideoAd:(VWInterstitialVideoAd *)interstitialVideoAd didFailToReceiveAdWithError:(NSError *)error {
    NSLog(@"Video Interstitial Ad did fail with error: %@",error.localizedDescription);
}

- (void)interstitialVideoAdWillPresentAd:(VWInterstitialVideoAd *)interstitialVideoAd {
    NSLog(@"Video Interstitial Ad will present:");
}

- (void)interstitialVideoAdWillDismissAd:(VWInterstitialVideoAd *)interstitialVideoAd {
    NSLog(@"Video Interstitial Ad will dismiss:");
}

- (void)interstitialVideoAdDidDismissAd:(VWInterstitialVideoAd *)interstitialVideoAd {
    NSLog(@"Video Interstitial Ad did dismiss:");
}
```

Once the ad is loaded successfully from the server, the **`VWInterstitialVideoAd`** will render it and notify when it's ready via the **`interstitialVideoAdReceiveAd`** callback. Any error during fetch or rendering will be received via the **`interstitialVideoAd:didFailToReceiveAdWithError`** callback.

**`interstitialVideoAdWillPresentAd `**, **`interstitialVideoAdWillDismissAd `** **`interstitialVideoAdDidDismissAd `** callbacks are notify presenting and dismissal of the VideoInterstitial. No code needs to be added there. Use those callbacks in case you want to do some extra stuff regarding to your app's logic.