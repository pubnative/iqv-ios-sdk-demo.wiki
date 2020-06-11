# IQV IOS SDK Integration and Configuration

## Requirements
- You will be provided with a parameter set by your account manager. This consists of 2 string values for `appToken` and `partnerKeyword`. In addition, your account manager will provide you with Zone IDs following the type of the ad that you requested. It possible also to request multiple Zone IDs for each ad type.

- For development and testing you can use these values:

`appToken` = "543027b8e954474cbcd9a98481622a3b"
`partnerKeyword` = "adsdkexample"

| Ad Type      | Zone ID     |
| -----------  | ----------- |
| Banner       | 2           |
| MRECT        | 3           |
| Interstitial | 4           |
| Video        | 6           |

## Integrate HyBid SDK:

There are two versions of HyBid iOS SDK (Dynamic Framework and Static Framework). Follow the installation below depending on your need: 

### 1. Dynamic Framework:
 
**Cocoapods:**

* If you're using [CocoaPods](https://cocoapods.org), you can add the following line to your `Podfile`.

```ruby
pod 'HyBid', '1.4.6'
```
***_Please note that only version 1.4.6 (which is marked as a pre-release) is available for HyBid IQV SDK._**

or

**Manual:**

Download `HyBid.framework` from [here](https://github.com/pubnative/pubnative-hybid-ios-sdk/releases/download/1.4.6/HyBid.framework.zip) and simply drag and drop the `HyBid.framework` file to **Embedded Binaries** section on your projection configuration page.

1. Select your target and navigate to the **Build Phases**. Then, add a **Run Script** step to your build steps.

![](https://github.com/pubnative/pubnative-ios-sdk/blob/master/wiki-images/Add-Run-Script.png)

2. Put it after your step to Embed Frameworks, set it to use `/bin/sh` and enter the following script:

```shell
APP_PATH="${TARGET_BUILD_DIR}/${WRAPPER_NAME}"

find "$APP_PATH" -name 'HyBid.framework' -type d | while read -r FRAMEWORK
do
    FRAMEWORK_EXECUTABLE_NAME=$(defaults read "$FRAMEWORK/Info.plist" CFBundleExecutable)
    FRAMEWORK_EXECUTABLE_PATH="$FRAMEWORK/$FRAMEWORK_EXECUTABLE_NAME"
    echo "Executable is $FRAMEWORK_EXECUTABLE_PATH"

    EXTRACTED_ARCHS=()

    for ARCH in $ARCHS
    do
        echo "Extracting $ARCH from $FRAMEWORK_EXECUTABLE_NAME"
        lipo -extract "$ARCH" "$FRAMEWORK_EXECUTABLE_PATH" -o "$FRAMEWORK_EXECUTABLE_PATH-$ARCH"
        EXTRACTED_ARCHS+=("$FRAMEWORK_EXECUTABLE_PATH-$ARCH")
    done

    echo "Merging extracted architectures: ${ARCHS}"
    lipo -o "$FRAMEWORK_EXECUTABLE_PATH-merged" -create "${EXTRACTED_ARCHS[@]}"
    rm "${EXTRACTED_ARCHS[@]}"

    echo "Replacing original executable with thinned version"
    rm "$FRAMEWORK_EXECUTABLE_PATH"
    mv "$FRAMEWORK_EXECUTABLE_PATH-merged" "$FRAMEWORK_EXECUTABLE_PATH"

done
```

### 2. Static Framework

**Manual:**

Download HyBid resources from [here](https://github.com/pubnative/pubnative-hybid-ios-sdk/releases/download/1.4.6/HyBidStatic.zip), unzipped, and drag and drop the `HyBid.framework` file and `OMSDK_Pubnativenet.framework` to **Embedded Binaries** section on your projection configuration page. In addition, you need to add `iqv.bundle` to the **Copy Bundle Resource** in **Build Phases**.

**NOTE: Importing the framework**

The SDK uses a macro to differentiate between dynamic and static framework, use `HyBidStatic` when importing the static framework (For the sake of simplicity, we will use HyBid for the wiki): 

```
#ifdef STATIC_LIB
    #import <HyBidStatic/HyBidStatic.h>
#else
    #import <HyBid/HyBid.h>
#endif
```

Please check the example code as a reference. 

## Initialise SDK

Add the **`HyBid.framework`** to your code.

**Swift:**
```swift
import HyBid
```

**Objective-C:**
```objective-c
#import <HyBid/HyBid.h>
```

In order to initialize a request, you must call `init()` before requesting for ads.

**Swift:**
```swift
HyBid.initWithAppToken("<YOUR_APP_TOKEN_HERE>", "<YOUR_PARTNER_KEYWORD_HERE>") { (success) in
            if (success) {
                print("HyBid Successfully Initialized")
            }
        }
```

**Objective-C:**
```objective-c
[HyBid initWithAppToken:@"<YOUR_APP_TOKEN_HERE>" withPartnerKeyword:@"<YOUR_PARTNER_KEYWORD_HERE>" completion:^(BOOL success) {
        if (success) {
            NSLog(@"HyBid initialisation completed");
        }
    }];
```


### Change configuration at runtime

If you have to reconfigure HyBid SDK at runtime you can call `reconfigure()` with new parameters. These will be used from the next ad requests onwards

```
[HyBid reconfigure:<#(NSString *)#> withPartnerKeyword:<#(NSString *)#> completion:<#^(BOOL)completion#>];
```

## Advanced Setup:

There are certain parameters that should be configured in the SDK before doing any type of interaction with it. Ensure to configure these parameters only 1 per session.

### CCPA Support

1. To set the U.S. Privacy String use `setIABUSPrivacyString` method, e.g.

**Objective-C:**
```objective-c
[[VWAdLibrary shared] setIABUSPrivacyString:@"1YYN"];
```

**Swift:**
```swift
VWAdLibrary.shared().setIABUSPrivacyString("1YYN")
```

2. To read the stored value, use `getIABUSPrivacyString` method, e.g.

**Swift:**
```swift
let storedUSPrivacyString = VWAdLibrary.shared().getIABUSPrivacyString()
```

**Objective-C:**
```objective-c
NSString *storedUSPrivacyString = [[VWAdLibrary shared] getIABUSPrivacyString];
```

3. To remove the stored value, use `removeIABUSPrivacyString` method, e.g.

**Swift:**
```swift
VWAdLibrary.shared().removeIABUSPrivacyString()
```

**Objective-C:**
```objective-c
[[VWAdLibrary shared] removeIABUSPrivacyString];
```

### If your app is COPPA compliant:

**Swift:**
```swift
HyBid.setCoppa(Bool)
```

**Objective-C:**
```objective-c
[HyBid setCoppa:BOOL];
```
### Test Mode
In development, you should set Test Mode as true for our SDK and disable it in the release. It allows not to track impressions and tracks on the server side of development application:

**Swift:**
```swift
HyBid.setTestMode(Bool)
```

**Objective-C:**
```objective-c
[HyBid setTestMode:BOOL];
```

### Targeting

If you want to improve targeting, first configure the **`HyBidTargetingModel`** object that you want to pass on and then invoke the following method:

**Swift:**
```swift
var targeting = HyBidTargetingModel()
targeting.age = <AGE>
targeting.interests = <ARRAY_OF_THE_INTERESTS>
targeting.gender = "<GENDER>"     // "f" for female, "m" for male
HyBid.setTargeting(targeting)
```

**Objective-C:**
```objective-c
HyBidTargetingModel *targeting = [[HyBidTargetingModel alloc] init];
targeting.age = <AGE>;
targeting.interests = <ARRAY_OF_THE_INTERESTS>;
targeting.gender = "<GENDER>";     // "f" for female, "m" for male
[HyBid setTargeting:targeting];
```

## Logging

You can control the level of log that you want to see in your console. As default **`HyBidLogger`** is set to **`HyBidLogLevelDebug`**. There are 5 HyBidLogLevels;
- HyBidLogLevelNone
- HyBidLogLevelError
- HyBidLogLevelWarning
- HyBidLogLevelInfo
- HyBidLogLevelDebug

If you want to set a different HyBidLogLevel in your app, the best place is to do it in the HyBid initialization part.

**Swift:**
```swift
HyBid.initWithAppToken("<YOUR_APP_TOKEN_HERE>", "<YOUR_PARTNER_KEYWORD_HERE>") { (success) in
            if (success) {
                HyBidLogger.setLogLevel(HyBidLogLevelDebug)
                print("HyBid Successfully Initialized")
            }
        }
```

**Objective-C:**
```objective-c
[HyBid initWithAppToken:@"<YOUR_APP_TOKEN_HERE>" withPartnerKeyword:@"<YOUR_PARTNER_KEYWORD_HERE>" completion:^(BOOL success) {
        if (success) {
            [HyBidLogger setLogLevel:HyBidLogLevelDebug];
            NSLog(@"HyBid initialisation completed");
        }
    }];
```

## Displaying Ads with HyBid:

* [Banner/MRect/Leaderboard Ads](https://github.com/pubnative/iqv-ios-sdk-demo/wiki/HyBid-Banner-Ads)
* [Interstitial Ads](https://github.com/pubnative/iqv-ios-sdk-demo/wiki/HyBid-Interstitial-Ads)
* [Video Ads](https://github.com/pubnative/iqv-ios-sdk-demo/wiki/HyBid-Video-Ads)
