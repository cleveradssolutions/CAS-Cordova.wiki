To use the plugin, you need to add it to the project by following the next steps:
1. Open command line
2. Navigate to Project directory with `package.json` file.  
`cd path-to-project`

## Solutions
Clever Ads Solutions provide ready-made solutions for you to choose from.  
Such solutions do not require you to add each network adapter separately in dependencies. One dependency per solution is enough.
- **An Optimal Ads Solutions** contains a number of stable partner networks that are recommended for use in most applications.  
3. Add Optimal Ads solution plugin  
`cordova plugin add @cleveradssolutions/cas.cordova.optimal`

- **A Families Ads Solutions** designed for applications tagged at a children's audience.  
The solution is fully compatible with apps in the [Google Families Ads Program](#google-families-ads-program), read more below.
3. Add Families Ads solution plugin  
`cordova plugin add @cleveradssolutions/cas.cordova.families`

> ⭐ To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Cordova?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Cordova/subscription)  

In the table you can see which partners are included in the solutions.
| Network | Banner | Interstitial | Rewarded | Optimal | Families  | Privacy Policy | Notes |
|:-------:|:------:|:------------:|:--------:|:-------:|:---------:|:--------------:|:-----:|
| [CAS Base](https://cleveradssolutions.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://cleveradssolutions.com/privacy-policy) | [Notes](https://github.com/cleveradssolutions/CAS-Android/releases) |
| [Google Ads](https://admob.google.com/home) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://policies.google.com/technologies/ads) | [Notes](https://developers.google.com/admob/android/rel-notes) |
| [Unity Ads](https://unity.com/solutions/unity-ads) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://unity3d.com/legal/privacy-policy) | [Notes](https://github.com/Unity-Technologies/unity-ads-android/releases) |
| [IronSource](https://www.ironsrc.com) | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/) | [Notes](https://developers.ironsrc.com/ironsource-mobile/android/sdk-change-log/) |
| [AdColony](https://www.adcolony.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://www.adcolony.com/privacy-policy/) | [Notes](https://github.com/AdColony/AdColony-Android-SDK/blob/master/link.md) |
| [Kidoz](https://kidoz.net) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :white_check_mark: | [link](https://kidoz.net/privacy-policy/) | [Notes](https://github.com/Kidoz-SDK/KIDOZ_Android_SDK_Example-Android-Studio/blob/master/link.md) |
| [SuperAwesome](https://www.superawesome.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :white_check_mark: | [link](https://www.superawesome.com/privacy-hub/privacy-policy/) | [Notes](https://sa-mobile-sdk-android.superawesome.tv/) |
| [Vungle](https://vungle.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://vungle.com/privacy/) | [Notes](https://github.com/Vungle/Android-SDK/blob/master/link.md) |
| [AppLovin](https://www.applovin.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://www.applovin.com/privacy/) | [Notes](https://github.com/AppLovin/AppLovin-MAX-SDK-Android/releases) |
| [InMobi](https://www.inmobi.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://www.inmobi.com/privacy-policy/) | [Notes](https://support.inmobi.com/monetize/download-sdk/android-links) |
| [Meta AN](https://www.facebook.com/business/marketing/audience-network) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [link](https://developers.facebook.com/docs/audience-network/policy/) | [Notes]() |
| [MyTarget](https://target.my.com/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [link](https://legal.my.com/us/mytarget/privacy/) | [Notes](https://target.my.com/help/partners/androidhistory/en) |
| [Mintegral](https://www.mintegral.com/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [link](https://www.mintegral.com/en/privacy/) | [Notes](http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-android&lang=en) |
| [Pangle](https://www.pangleglobal.com/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [link](https://www.pangleglobal.com/privacy/enduser-en) | [Notes]() |
| [Tapjoy](https://www.tapjoy.com/) | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [link](https://www.tapjoy.com/legal/players/privacy-policy/) | :heavy_minus_sign: |
| [Yandex Ads](https://yandex.com/dev/mobile-ads/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [link](https://yandex.com/legal/mobileads_sdk_agreement/) | [Notes](https://github.com/yandexmobile/yandex-ads-sdk-android/blob/master/SDK/mobileads/link.md) |
| [Chartboost](https://www.chartboost.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | [link](https://www.cookiebot.com/en/privacy-policy-generator-gdpr/) | [Notes](https://answers.chartboost.com/en-us/child_article/android-amazon) |

CAS provide several solutions to choose from: [Optimal Ads](#optimal-ads-solution) or [Families Ads](#families-ads-solution).
### Optimal Ads Solution 
3. Add Optimal Ads solution plugin  
`cordova plugin add @cleveradssolutions/cas.cordova.optimal`

The solution of mediation networks that are always recommended to be used:  
|      Network     |       Banner       |    Interstitial    |      Rewarded      | Privacy Policy |       Home       |
|:----------------:|:------------------:|:------------------:|:------------------:|----------------|:----------------:|
|    Google Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://policies.google.com/technologies/ads) | [admob.google.com](https://admob.google.com/home) |
|     Unity Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://unity3d.com/legal/privacy-policy) |     [unity.com](https://unity.com/solutions/unity-ads)    |
|    IronSource    | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/) |    [ironsrc.com](https://www.ironsrc.com)   |
|     AdColony     | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.adcolony.com/privacy-policy/) |   [adcolony.com](https://www.adcolony.com)   |
|       Kidoz      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://kidoz.net/privacy-policy/) |     [kidoz.net](https://kidoz.net)    |
|      Vungle      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://vungle.com/privacy/) |    [vungle.com](https://vungle.com)    |
|     AppLovin     | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.applovin.com/privacy/) |   [applovin.com](https://www.applovin.com)   |
|      InMobi      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.inmobi.com/privacy-policy/) |    [inmobi.com](https://www.inmobi.com)    |
| Audience Network | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.facebook.com/docs/audience-network/policy/) |   [facebook.com](https://www.facebook.com/business/marketing/audience-network)   |
|    FairBid    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.fyber.com/privacy-policy/) |    [fyber.com](https://www.fyber.com/)    |
|    Mintegral    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.mintegral.com/en/privacy/) |    [mintegral.com](https://www.mintegral.com/)    |

### Families Ads Solution
3. Add Families Ads solution plugin  
`cordova plugin add @cleveradssolutions/cas.cordova.families`

Google is focused on providing a great experience for families on Google Play and wants to help make sure that any ads served to children are appropriate and compliant with our policies. Review our ads and monetization policy in the Developer Policy Center.

If your app's target audience includes children and serves ads using an ad SDK, you must use one of the ad SDKs below. The following ad SDKs have self-certified that their compliance with Play’s [Families Ads Program](https://play.google.com/about/monetization-ads/families-ads-program/) requirements.

> Quote from the Google [Families Ads program](https://support.google.com/googleplay/android-developer/answer/9283445) page.

|      Network     |       Banner       |    Interstitial    |      Rewarded      | Privacy Policy |       Home       |
|:----------------:|:------------------:|:------------------:|:------------------:|----------------|:----------------:|
|    Google Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://policies.google.com/technologies/ads) | [admob.google.com](https://admob.google.com/home) |
|     Unity Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://unity3d.com/legal/privacy-policy) |     [unity.com](https://unity.com/solutions/unity-ads)    |
|    IronSource    | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/) |    [ironsrc.com](https://www.ironsrc.com)   |
|     AdColony     | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.adcolony.com/privacy-policy/) |   [adcolony.com](https://www.adcolony.com)   |
|       Kidoz      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://kidoz.net/privacy-policy/) |     [kidoz.net](https://kidoz.net)    |
|      Vungle      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://vungle.com/privacy/) |    [vungle.com](https://vungle.com)    |
|     AppLovin     | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.applovin.com/privacy/) |   [applovin.com](https://www.applovin.com)   |
|      InMobi      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.inmobi.com/privacy-policy/) |    [inmobi.com](https://www.inmobi.com)    |
| SuperAwesome | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.superawesome.com/privacy-hub/privacy-policy/) |    [superawesome.com](https://www.superawesome.com)    |   

***
> **What’s Next?**  
> 
> - Follow our integration guides and configure our sdk:
>   - [Initialize Manager](Initialize-SDK)
> - [Verify your integration](Verify-Integration)