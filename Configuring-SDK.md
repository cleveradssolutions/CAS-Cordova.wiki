> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).  

[Settings to initialize mediation managers](#settings-to-initialize-mediation-managers)
- [Test Ad Mode](#test-ad-mode)
- [Manager Ids](#manager-ids)
- [Allowed ads types in app](#allowed-ads-types-in-app)

[General Ads settings](#general-ads-settings)
- [Banner Size](#banner-size)
- [Banner Refresh rate](#banner-refresh-rate)
- [Interstitial impression interval](#interstitial-impression-interval)
- [Allow Interstitial Ad when the cost of the Rewarded Ad is lower](#allow-interstitial-ad-when-the-cost-of-the-rewarded-ad-is-lower)
- [Loading mode](#loading-mode)
- [Debug log mode](#debug-log-mode)
- [Analytics collection](#analytics-collection)
- [Audience Tagged](#audience-tagged)
- [Muted Ad sounds](#muted-ads-sounds)
***

In your Cordova project you can modify default settings for each native platform at runtime.  

## Loading mode
Managing ad availability is not easy. Keeping a balance between maximum ad availability while minimizing waste (network calls - which may affect user experience and data usage - and calls to mediated networks APIs - which may negatively impact eCPM if their inventory never gets to be shown to a user) can turn out to be harder than expected. In fact, often, it is simply guess work as you cannot predict ahead of time when a user will reach a moment in your application or game where it makes sense to show an Interstitial or offer the possibility to watch a Rewarded ad.

When you try to time your ad requests, this often results in not having a fill when you need it or having wasted fills that are never shown.  
The CAS SDK provides an “auto-request” feature to address this problem.  
By default, CAS SDK starts with auto-request enabled for all managers.  

This means two things:
- When a user finishes watching an ad, CAS immediately tries to replace that ad.
- When a certain placement has trouble obtaining a fill (no traditional mediated network has available inventory and no programmatic demand is bidding within a predetermined amount of time), CAS continues trying to ensure that placement gets a fill by restarting the entire ad request process. This is performed in exponentially increasing time intervals to optimize the chances of getting a fill while minimizing usage of device resources.  

However, you can choose to disable auto-request when you set `Manual` loading mode.

|        Mode        |  Load<sup>[*1](#load-f-1)</sup>  | Impact on App performance | Memory usage |        Actual ads<sup>[*2](#actual-f-2)</sup>       |
|:------------------:|:------:|:-------------------------:|:------------:|:------------------------:|
|   FastestRequests  |  Auto  |         Very high         |     High     |       Most relevant      |
|    FastRequests    |  Auto  |            High           |    Balance   |      High relevance      |
|  Optimal *(Default)*  |  Auto  |          Balance          |    Balance   |          Balance         |
|   HighPerformance  |  Auto  |            Low            |      Low     |       Possible loss      |
| HighestPerformance |  Auto  |          Very low         |      Low     |       Possible loss      |
|       Manual      | Manual<sup>[*3](#manual-f-3)</sup> |          Very low         |      Low     | Depends on the frequency |

<b id="load-f-1">^1</b>: Auto control load mediation ads starts immediately after initialization and will prepare displays automatically.  

<b id="actual-f-2">^2</b>: Potential increase in revenue by increasing the frequency of ad requests. At the same time, it greatly affects the performance of the application.  

<b id="manual-f-3">^3</b>: Manual control loading mediation ads requires manual preparation of advertising content for display. Use ad loading methods before trying to show: `CAS.MobileAds.manager.LoadAd()`. 

Change the Waterfall loading mode using the following method:
```js
CleverAdsSolutions.setLoadingMode(loadingMode, successCallback, errorCallback)
```
`loadingMode: 0 is FastestRequests, 1 - FastRequests, 2 - Optimal (Default), 3 - HighPerformance, 4 - HighestPerformance, 5 - Manual (need to call loadAd before showing the ad)`

## Analytics collection
If your application uses [Google Analytics (Firebase)](https://firebase.google.com/docs/analytics) then Clever Ads Solutions collects ad impressions and states to analytic.  
Disabling analytics collection may save internet traffic and improve application performance.   
> The Analytics collection has no effect on ad revenue.  

Change the analytics collection flag at any time using the following method:
```js
CleverAdsSolutions.setAnalyticsCollectionEnabled(isEnable, successCallback, errorCallback)
```

## Audience Tagged
Choose the audience your game is targeting.  
```js
CleverAdsSolutions.setTaggedAudience(audience, successCallback, errorCallback)
```
`audience: 0 is Undefined, 1 - Children, 2 - Not children`

## Muted Ads Sounds
Sounds in ads mute state.  
Disabled by default.  
```js
CleverAdsSolutions.setMutedAdSounds(isMute, successCallback, errorCallback)
```

***
> **What’s Next?**  
> 
> - Follow our integration guides:
>   - [Include Android](Include-Android) and add [Android solutions](Android-solutions)
>   - [Include iOS](Include-iOS) and add [iOS solutions](iOS-solutions).