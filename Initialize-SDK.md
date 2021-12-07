> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

- [Initialize MediationManager](#initialize-mediationmanager)
- [Always test with test ads](#always-test-with-test-ads)
- [Allowed ads types in app](#allowed-ads-types-in-app)
***

## Initialize MediationManager
A `managerID` is a unique ID number assigned to each of your ad placements when they're created in CAS. The manager ID is added to your app's code and used to identify ad requests.  

If you haven't created an CAS account and registered an app yet, now's a great time to do so at [cleveradssolutions.com](https://cleveradssolutions.com). In a real app, it is important that you use your actual CAS manager ID.  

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

## Always test with test ads
When building and testing your apps, make sure you use test ads rather than live, production ads. Failure to do so can lead to suspension of your account.

⚠️ Key Point: Make sure you replace these test ad mode to `false` before publishing your app. 

## Allowed ads types in app
To improve the performance of your application, we recommend that you only allow ad types that will actually be used in the application.
For example: `banner: true`.

***
> **What’s Next?**  
> 
> - Check out the [Ad Content Callback](Ad-Content-Callback).
> - Follow our integration guides and implement our Ad Units:
>   - [Banner](Banner-Ads)
>   - [Interstitial](Interstitial-Ads)
>   - [Rewarded](Rewarded-Ads)
>   - [AppReturn](App-Return-Ads)