> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).
- [Test Device IDs](#test-device-ids)
- [Muted Ad sounds](#muted-ad-sounds)
- [Waterfall Loading Mode](#waterfall-loading-mode)
- [Analytics collection](#analytics-collection)
***

## Test Device IDs
Identifiers corresponding to test devices which will always request test ads.  
The test device identifier for the current device is logged to the console when the first ad request is made.  

```js
CleverAdsSolutions(testIds, successCallback, errorCallback)
```
`testIds is the massive of Test Device IDs`

## Muted Ads Sounds
Sounds in ads mute state.  
Disabled by default.  
```js
CleverAdsSolutions.setMutedAdSounds(isMute, successCallback, errorCallback)
```

## Loading mode
Managing ad availability is not easy. Keeping a balance between maximum ad availability while minimizing waste (network calls - which may affect user experience and data usage - and calls to mediated networks APIs - which may negatively impact eCPM if their inventory never gets to be shown to a user) can turn out to be harder than expected. In fact, often, it is simply guess work as you cannot predict ahead of time when a user will reach a moment in your application or game where it makes sense to show an Interstitial or offer the possibility to watch a Rewarded ad.

When you try to time your ad requests, this often results in not having a fill when you need it or having wasted fills that are never shown.  
The CAS SDK provides an “auto-request” feature to address this problem.  
By default, CAS SDK starts with auto-request enabled for all managers.  

This means two things:
- When a user finishes watching an ad, CAS immediately tries to replace that ad.
- When a certain placement has trouble obtaining a fill (no traditional mediated network has available inventory and no programmatic demand is bidding within a predetermined amount of time), CAS continues trying to ensure that placement gets a fill by restarting the entire ad request process. This is performed in exponentially increasing time intervals to optimize the chances of getting a fill while minimizing usage of device resources.  

However, you can choose to disable auto-request when you set `Manual` loading mode.

|        Mode        |  Load<sup>[*1](#load-f-1)</sup>  | Impact on App performance | Memory usage |        Actual ads<sup>[*2](#actual-f-2)</sup>       | LoadingMode Constant |
|:------------------:|:------:|:-------------------------:|:------------:|:------------------------:|:-----:|
|   FastestRequests  |  Auto  |         Very high         |     High     |       Most relevant      |   0   |
|    FastRequests    |  Auto  |            High           |    Balance   |      High relevance      |   1   |
|  Optimal *(Default)*  |  Auto  |          Balance          |    Balance   |          Balance         |   2   |
|   HighPerformance  |  Auto  |            Low            |      Low     |       Possible loss      |   3   |
| HighestPerformance |  Auto  |          Very low         |      Low     |       Possible loss      |   4   |
|       Manual      | Manual<sup>[*3](#manual-f-3)</sup> |          Very low         |      Low     | Depends on the frequency |   5   |

<b id="load-f-1">^1</b>: Auto control load mediation ads starts immediately after initialization and will prepare displays automatically.  

<b id="actual-f-2">^2</b>: Potential increase in revenue by increasing the frequency of ad requests. At the same time, it greatly affects the performance of the application.  

<b id="manual-f-3">^3</b>: Manual control loading mediation ads requires manual preparation of advertising content for display. Use ad loading methods before trying to show: `CleverAdsSolutions.loadAd(adConstant, successCallback, errorCallback)`. 

Change the Waterfall loading mode using the following method:
```js
CleverAdsSolutions.setLoadingMode(loadingMode, successCallback, errorCallback)
```

## Analytics collection
If your application uses [Google Analytics (Firebase)](https://firebase.google.com/docs/analytics) then Clever Ads Solutions collects ad impressions and states to analytic.  
Disabling analytics collection may save internet traffic and improve application performance.   
> The Analytics collection has no effect on ad revenue.  

Change the analytics collection flag at any time using the following method:
```js
CleverAdsSolutions.setAnalyticsCollectionEnabled(isEnable, successCallback, errorCallback)
```

***
> **What’s Next?**  
>
> - Please see the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.
> - [Initialize SDK](Initialize-SDK)
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Return Ads](App-Return-Ads)