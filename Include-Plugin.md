[CAS Base]: https://cleveradssolutions.com
[casNotes]: https://github.com/cleveradssolutions/CAS-Android/releases
[Google Ads]: https://admob.google.com/home
[amNotes]: https://developers.google.com/admob/android/rel-notes
[Unity Ads]: https://unity.com/solutions/unity-ads
[unNotes]: https://github.com/Unity-Technologies/unity-ads-android/releases
[IronSource]: https://www.ironsrc.com
[isNotes]: https://developers.ironsrc.com/ironsource-mobile/android/sdk-change-log
[acNotes]: https://github.com/AdColony/AdColony-Android-SDK/blob/master/CHANGELOG.md
[Kidoz]: https://kidoz.net
[kzNotes]: https://github.com/Kidoz-SDK/KIDOZ_Android_SDK_Example-Android-Studio/blob/master/CHANGELOG.md
[SuperAwesome]: https://www.superawesome.com
[saNotes]: https://github.com/SuperAwesomeLTD/sa-mobile-sdk-android/blob/master/CHANGELOG.md
[Vungle]: https://vungle.com
[vunNotes]: https://github.com/Vungle/Android-SDK/blob/master/CHANGELOG.md
[AppLovin]: https://www.applovin.com
[alNotes]: https://github.com/AppLovin/AppLovin-MAX-SDK-Android/releases
[InMobi]: https://www.inmobi.com
[imNotes]: https://github.com/InMobi/sdk-sample-code-android/blob/master/sdk/ChangeLog.md
[Meta AN]: https://www.facebook.com/business/marketing/audience-network
[metaNotes]: https://developers.facebook.com/docs/audience-network/changelog-android
[MyTarget]: https://target.my.com
[mtNotes]: https://target.my.com/help/partners/androidhistory/en
[Mintegral]: https://www.mintegral.com
[minNotes]: http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-android&lang=en
[Pangle]: https://www.pangleglobal.com
[Tapjoy]: https://www.tapjoy.com
[tjNotes]: https://dev.tapjoy.com/en/android-sdk/Changelog/
[Yandex Ads]: https://yandex.com/dev/mobile-ads
[yaNotes]: https://github.com/yandexmobile/yandex-ads-sdk-android/blob/master/SDK/mobileads/CHANGELOG.md
[Chartboost]: https://www.chartboost.com
[cbNotes]: https://answers.chartboost.com/en-us/child_article/android-amazon
[DigitalTurbine]: https://www.digitalturbine.com
[dtNotes]: https://developer.digitalturbine.com/hc/en-us/articles/360010834177-Marketplace-Android-Changelog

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

| Network | Banner | Interstitial | Rewarded | Optimal | Families  | Notes |
|:-------:|:------:|:------------:|:--------:|:-------:|:---------:|:-----:|
| [CAS Base] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][casNotes] |
| [Google Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][amNotes] |
| [Unity Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][unNotes] |
| [IronSource] | :heavy_minus_sign: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][isNotes] |
| [AdColony] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][acNotes] |
| [Kidoz] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :ballot_box_with_check: | [Notes][kzNotes] |
| [SuperAwesome] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :ballot_box_with_check: | [Notes][saNotes] |
| [Vungle] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][vunNotes] |
| [InMobi] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][imNotes] |
| [Chartboost] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][cbNotes] |
| [DigitalTurbine] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][dtNotes] |
| [AppLovin] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][alNotes] |
| [Meta AN] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][metaNotes] |
| [MyTarget] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][mtNotes] |
| [Mintegral] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][minNotes] |
| [Pangle] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :heavy_minus_sign: |
| [Tapjoy] | :heavy_minus_sign: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][tjNotes] |
| [Yandex Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][yaNotes] |

## Google Families Ads Program
> 🌟 If your application does not participate in Families Ads program, then you can safely skip steps **Advertising ID** and **App set ID**.  

Google is focused on providing a great experience for families on Google Play and wants to help make sure that any ads served to children are appropriate and compliant with our policies. Review google ads and monetization policy in the [Developer Policy Center](https://play.google.com/about/families/ads-monetization/).  

If your app's target audience includes children and serves ads using an ad SDK, you must use one of the ad SDKs below. The following ad SDKs have self-certified that their compliance with Play’s хFamilies Ads Program](https://play.google.com/about/monetization-ads/families-ads-program/) requirements.

> Quote from the [Google Families Ads program page](https://support.google.com/googleplay/android-developer/answer/9283445?hl=en).

### Advertising ID
The [advertising ID](https://support.google.com/googleplay/android-developer/answer/6048248?hl=en) is a unique, user-resettable ID for advertising, provided by Google Play services.  

With Android 12 many mediation partners are starting to include the `com.google.android.gms.permission.AD_ID` permission in the SDK’s library manifest but Families Policy, require that apps not use the Ad ID.  
You must prevent the permission from getting merged into your app by including the following element in your manifest.
To do this, just add the following line to your app `AndroidManifest.xml` file inside the `<manifest>` tag but outside the `<application>` tag:
```xml
<uses-permission android:name="com.google.android.gms.permission.AD_ID" tools:node="remove"/>
</manifest>
```

## Advanced Integration 
Advanced Integration  makes it possible to choose any variations of mediation networks.  
Feel free not to use ready-made (`optimal` or `families`) solutions, and choose which mediated ad networks you want to integrate by adding following `plugins` to your project.  

### Base sdk
:zap: Note: When you are not using a ready-made solution, you must add a CAS Base (`cas-base`) plugin.
```
cordova plugin add @cleveradssolutions/cas.cordova.base`
```

#### Certified ad SDKs of Google Designed for Families
```
  cordova plugin add @cleveradssolutions/cas.cordova.admob        // Google Ads | Admob
  cordova plugin add @cleveradssolutions/cas.cordova.unity        // Unity Ads
  cordova plugin add @cleveradssolutions/cas.cordova.ironsource   // IronSource
  cordova plugin add @cleveradssolutions/cas.cordova.adcolony     // AdColony
  cordova plugin add @cleveradssolutions/cas.cordova.kidoz        // Kidoz
  cordova plugin add @cleveradssolutions/cas.cordova.vungle       // Vungle
  cordova plugin add @cleveradssolutions/cas.cordova.applovin     // AppLovin
  cordova plugin add @cleveradssolutions/cas.cordova.inmobi       // InMobi
  cordova plugin add @cleveradssolutions/cas.cordova.fyber        // DT Exchange 
  cordova plugin add @cleveradssolutions/cas.cordova.chartboost   // Chartboost 
```
#### Ad networks available only for children's audience.
The following networks are also certified Google Designed for Families, and cannot monetize applications that are not included children audience.
```
  cordova plugin add @cleveradssolutions/cas.cordova.superawesome // SuperAwesome
```
#### Not certified ad SDKs of Google Designed for Families
```
  cordova plugin add @cleveradssolutions/cas.cordova.facebook     // Meta Audience Network
  cordova plugin add @cleveradssolutions/cas.cordova.mytarget     // MyTarget
  cordova plugin add @cleveradssolutions/cas.cordova.mintegral    // Mintegral
  cordova plugin add @cleveradssolutions/cas.cordova.pangle       // Pangle
  cordova plugin add @cleveradssolutions/cas.cordova.tapjoy       // Tapjoy
  cordova plugin add @cleveradssolutions/cas.cordova.yandex       // Yandex Ads
  cordova plugin add @cleveradssolutions/cas.cordova.bigo       // Bigo
```

***
> **What’s Next?**  
> 
> - Follow our integration guides and configure our sdk:
>   - [Initialize Manager](Initialize-SDK)
> - [Verify your integration](Verify-Integration)