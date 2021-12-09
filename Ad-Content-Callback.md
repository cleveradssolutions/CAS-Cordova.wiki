Through the use of `Cordova Events`, you can listen for lifecycle events, such as when an ad is loaded, closed or the user leaves the app. 

```js
function onDeviceReady() {
    // Banner Events
    window.addEventListener('0_Loaded', onBannerLoaded);
    window.addEventListener('0_LoadFailed', onBannerLoadFailed);
    window.addEventListener('0_Shown', onBannerShown);
    window.addEventListener('0_ShowFailed', onBannerShowFailed);
    window.addEventListener('0_Clicked', onBannerClicked);
    window.addEventListener('0_Closed', onBannerClosed);

    // Interstitial Events
    window.addEventListener('1_Loaded', onInterstitialLoaded);
    window.addEventListener('1_LoadFailed', onInterstitialLoadFailed);
    window.addEventListener('1_Shown', onInterstitialShown);
    window.addEventListener('1_ShowFailed', onInterstitialShowFailed);
    window.addEventListener('1_Clicked', onInterstitialClicked);
    window.addEventListener('1_Closed', onInterstitialClosed);
    window.addEventListener('1_Complete', onInterstitialComplete);

    // Rewarded Events
    window.addEventListener('2_Loaded', onRewardedLoaded);
    window.addEventListener('2_LoadFailed', onRewardedLoadFailed);
    window.addEventListener('2_Shown', onRewardedShown);
    window.addEventListener('2_ShowFailed', onRewardedShowFailed);
    window.addEventListener('2_Clicked', onRewardedClicked);
    window.addEventListener('2_Closed', onRewardedClosed);
    window.addEventListener('2_Complete', onRewardedComplete);
}

// Banner functions
function onBannerLoaded() {
   // Executed when the banner ad was loaded.
}

function onBannerLoadFailed() {
   // Executed when the banner ad is failed to load.
}

function onBannerShown() {
   // Executed when the banner ad is begin displayed.
}

function onBannerShowFailed() {
   // Executed when the banner ad is failed to display.
}

function onBannerClicked() {
   // Executed when the user clicks on a banner ad.
}

function onBannerClosed() {
   // Executed when the banner ad is closed.
}

// Interstitial functions
function onInterstitialLoaded() {
   // Executed when the interstitial ad was loaded.
}

function onInterstitialLoadFailed() {
   // Executed when the interstitial ad is failed to load.
}

function onInterstitialShown() {
   // Executed when the interstitial ad is begin displayed.
}

function onInterstitialShowFailed() {
   // Executed when the interstitial ad is failed to display.
}

function onInterstitialClicked() {
   // Executed when the user clicks on an interstitial ad.
}

function onInterstitialClosed() {
   // Executed when the interstitial ad is closed.
}

function onInterstitialComplete() {
   // Executed when the interstitial ad is completed.
}

// Rewarded functions
function onRewardedLoaded() {
   // Executed when the rewarded ad was loaded.
}

function onRewardedLoadFailed() {
   // Executed when the rewarded ad is failed to load.
}

function onRewardedShown() {
   // Executed when the rewarded ad is begin displayed.
}

function onRewardedShowFailed() {
   // Executed when the rewarded ad is failed to display.
}

function onRewardedClicked() {
   // Executed when the user rewarded on a rewarded ad.
}

function onRewardedClosed() {
   // Executed when the rewarded ad is closed.
}

function onRewardedComplete() {
   // Executed when the rewarded ad is completed.
}

```

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Return Ads](App-Return-Ads)