> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-SDK). 

- [Ad Size](#ad-size)
  - [Adaptive Banners](#adaptive-banners)
  - [Smart Banners](#smart-banners)
- [Ad Position](#ad-position)
- [Load Banner Ad](#load-banner-ad)
- [Check Ad Availability](#check-ad-availability)
- [Banner refresh rate](#banner-refresh-rate)
- [Show Banner](#show-banner)
- [Hide Banner](#hide-banner)
***

Banner ads occupy a spot within an app's layout, either at the top or bottom of the device screen. They stay on screen while users are interacting with the app, and can refresh automatically after a certain period of time. If you're new to mobile advertising, they're a great place to start.  

This guide shows you how to integrate banner ads from CAS into an Android app. Banner ads are displayed in CASBannerView objects from module CleverAdsSolutions, so the first step toward integrating banner ads is to include a CASBannerView in your view hierarchy. This is typically done either with the layout or programmatically.

## Ad Size
To set banner size, you need call:
```js
CleverAdsSolutions.setBannerSizeId(AdSize constant, successCallback, errorCallback)
```

| Size in dp (WxH) |      Description     |    Availability    |  AdSize constant |
|:----------------:|:--------------------:|:------------------:|:----------------:|
|      320x50      |    Standard Banner   | Phones and Tablets |         1        |
|      728x90      |    IAB Leaderboard   |       Tablets      |         4        |
|      300x250     | IAB Medium Rectangle | Phones and Tablets |         5        |

### Adaptive Banners
Adaptive banners are the next generation of responsive ads, maximizing performance by optimizing ad size for each device.  
To pick the best ad size, adaptive banners use fixed aspect ratios instead of fixed heights. This results in banner ads that occupy a more consistent portion of the screen across devices and provide opportunities for improved performance. [You can read more in this article.](https://developers.google.com/admob/android/banner/adaptive)

```js
// To set an adaptive banner, you need call:
CleverAdsSolutions.setBannerSizeId(2, successCallback, errorCallback)
```

### Smart Banners
Typically, Smart Banners on phones have a BANNER size. Or on tablets a LEADERBOARD size.

Use the static method getSmartBanner(context) in the AdSize class to get the smart AdSize object.
```js
// To set an adaptive banner, you need call:
CleverAdsSolutions.setBannerSizeId(3, successCallback, errorCallback)
```

## Ad Position
To set banner position, you need call:
```js
CleverAdsSolutions.setBannerPositionId(BannerPosition constant, successCallback, errorCallback)
```

|    Position    | BannerPosition constant |
|:--------------:|:-----------------------:|
|   Top Center   |            0            |
|    Top Left    |            1            |
|   Top Right    |            2            |
|  Bottom Center |            3            |
|   Bottom Left  |            4            |
|  Bottom Right  |            5            |

## Load Banner Ad 
By default, the auto-load ads mode is used and a load method does not need to be called.  
If you use `LoadingManagerMode.Manual` then please call load after create `CASBannerView` and change banner size.  
Also you can use the load for cancel current impression and load next ad.
```js
CleverAdsSolutions.loadAd(0, successCallback, errorCallback)
```
`0 - is a banner Ad Type constant`

## Check Ad Availability
You can ask for the ad availability directly by calling the following function:
```js
let isBannerReady = false

function isBannerReadyCallback(data) {
   isBannerReady = data["isReady"];
}

CleverAdsSolutions.isAdReady(0, isBannerReadyCallback, errorCallback) 
```
`0 - is a banner Ad Type constant`

## Banner refresh rate
An ad unit’s automatic refresh rate determines how often a new ad request is generated for that ad unit.  
You may also set a custom refresh rate of 5-360 seconds.  
Default: 30 seconds.  
The ad refresh for AdSize.MEDIUM_RECTANGLE is permanently disabled.  

```js
CleverAdsSolution.setRefreshBannerDelay(delay, successCallback, errorCallback) 
```

## Show Banner
To show banner, you need call: 
```js
CleverAdsSolution.showAd(0, successCallback, errorCallback) 
```
`0 - is a banner Ad Type constant`

## Hide Banner
To hide banner, you need call:
```js
CleverAdsSolution.hideBanner(successCallback, errorCallback) 
```
***
> **What’s Next?**  
> 
> - Try another ad format:
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Return Ads](App-Return-Ads)