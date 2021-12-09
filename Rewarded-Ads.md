> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-SDK). 

- [Load an ad](#load-an-ad)
- [Check the ad availability](#check-the-ad-availability)
- [Show the ad](#show-the-ad)
- [Allow Interstitial ads](#allow-interstitial-ads)
***
 
This guide explains how to integrate rewarded video ads into an Android app.  

## Load an ad
Manual load Rewarded ads.  
By default, the **auto-load ads mode is used** and a load method does not need to be called.  
If you use `LoadingManagerMode.Manual` then please call load before each show ad.  
```js
CleverAdsSolutions.loadAd(2, successCallback, errorCallback)
```
`2 - is a rewarded Ad Type constant`

## Check the ad availability
You can ask for the ad availability directly by calling the following function:
```js
let isRewardedReady = false

function isRewardedReadyCallback(data) {
   isRewardedReady = data["isReady"];
}

CleverAdsSolutions.isAdReady(2, isRewardedReadyCallback, errorCallback) 
```
`2 - is a rewarded Ad Type constant`

## Show the ad
Before displaying a rewarded ad to users, you must present the user with an explicit choice to view rewarded ad content in exchange for a reward. Rewarded ads must always be an opt-in experience.  

```js
CleverAdsSolutions.showAd(2, successCallback, errorCallback) 
```
`2 - is a rewarded Ad Type constant`

## Allow Interstitial ads
Sometimes a situation occurs when filling Rewarded ads is not enough, in this case, you can allow the display of Interstitial ads to receiving a reward in any case.  
Redirect rewarded video ad impressions to interstitial ads at higher cost per impression.  
Disabled by default.  
This option will compare ad cost and serve regular interstitial ads when rewarded video ads are expected to generate less revenue.  
Interstitial Ads does not require to watch the video to the end, but the `AdCallback.onComplete()` callback will be triggered in any case.  
```js
CleverAdsSolutions.setAllowInterstitialAdsWhenRewardedCostAreLower(isAllow, successCallback, errorCallback)
```

***
> **What’s Next?**  
> 
> - Try another ad format:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [App Return Ads](App-Return-Ads)