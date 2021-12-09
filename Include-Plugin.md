To use the plugin, you need to add it to the project by following the next steps:
1. Open command line
2. Navigate to Project directory with `package.json` file.  
`cd path-to-project`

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