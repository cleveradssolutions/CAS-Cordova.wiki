> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-SDK). 

- [Enable the ad](#enable-the-ad)
- [Skip next return](#skip-next-return)
***

The Return Ads which is displayed once the user returns to your application after a certain period of time.  
To minimize the intrusiveness, short time periods are ignored.  
Return ads are disabled by default.

### Enable the ad
If you want to enable the Return Ads, simply pass `true` in initialization json in `returnAds` parameter ([Initialize SDK](Initialize-SDK)).
```js
const settingsJson = {
    managerId: "demo",
    testMode: true,
    reward: true,
    interstitial: true,
    banner: true,
    returnAds: true
}

function onDeviceReady() {
    // Cordova is now initialized. Have fun!
    //initialize CAS manager with managerId: "demo" and enable test Ads, reward, inter, banner and return ads
    CleverAdsSolutions.initialize(settingsJson, function (response) {
        console.log(response);
    }, function (error) {
        console.log(error);
    });
}
```

### Skip next return
You can call this method when you intentionally redirect the user to another application (for example Google Play) and do not want them to see ads when they return to your application.
```js
CleverAdsSolutions.skipNextReturnAds(successCallback, errorCallback)
```

***
> **What’s Next?**  
> 
> - Try another ad format:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)