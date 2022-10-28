> :zap: Before you start  
> Make sure you have correctly [configure SDK](Configuring-SDK).
- [GDPR Managing Consent](#GDPR-Managing-Consent)
- [CCPA Compliance](#CCPA-Compliance)
- [COPPA and EEA Compliance](#COPPA-and-EEA-Compliance)
- [Unity User Consent module](#user-consent-module)
***

This documentation is provided for compliance with various privacy laws. If you are collecting consent from your users, you can make use of APIs discussed below to inform CAS and all downstream consumers of this information.  

A detailed article on the use of user data can be found in the [Privacy Policy](https://cleveradssolutions.com/privacy-policy).

> ⭐ We recommend to set Privacy API before initializing CAS SDK.

## GDPR Managing Consent
This documentation is provided for compliance with the European Union's [General Data Protection Regulation (GDPR)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679). In order to pass GDPR consent from your users, you should make use of the APIs and methods discussed below to inform CAS and all downstream consumers of this information.  

**Passing Consent** to CAS API, use this functions:  
When the user **provide consent** use:
```js
CleverAdsSolutions.setUserConsentStatus(1, successCallback, errorCallback) 
```
When the user **did not consent** use:
```js
CleverAdsSolutions.setUserConsentStatus(2, successCallback, errorCallback) 
```
By default, user consent management is passed on to media networks:
```js
CleverAdsSolutions.setUserConsentStatus(0, successCallback, errorCallback) 
``` 

## CCPA Compliance
This documentation is provided for compliance with the California Consumer Privacy Act (CCPA). In order to pass CCPA opt-outs from your users, you should make use of the APIs discussed below to inform CAS and all downstream consumers of this information.  

**Passing Opt-outs**
In the Android SDK v1.4, we added privacy methods to our AdsSettings API for additional support in CCPA compliance. To successfully pass us an opt-out signal, the publisher will need to provide CAS a signal to indicate whether CCPA legislation is applicable to the user in addition to the actual consent value.  

When user has **opted-in** to the sale of their data, as defined by the CCPA, and CAS should continue with our standard processing of user information.  
```js
CleverAdsSolutions.setDoNotSellStatus(2, successCallback, errorCallback) 
``` 
When user has **opted-out** to the sale of their data use:  
```js
CleverAdsSolutions.setDoNotSellStatus(1, successCallback, errorCallback) 
``` 
By default, user consent management is passed on to media networks. For reset state:
```js
CleverAdsSolutions.setDoNotSellStatus(0, successCallback, errorCallback) 
``` 

##  COPPA and EEA Compliance
This documentation is provided for additional compliance with the [Children’s Online Privacy Protection Act (COPPA)](https://www.ftc.gov/tips-advice/business-center/privacy-and-security/children%27s-privacy). Publishers may designate all inventory within their applications as being child-directed or as COPPA-applicable though our UI. Publishers who have knowledge of specific individuals as being COPPA-applicable should make use of the API discussed below to inform CAS and all downstream consumers of this information.  

You can mark your ad requests to receive treatment for users in the European Economic Area (EEA) under the age of consent. This feature is designed to help facilitate compliance with the General Data Protection Regulation (GDPR). Note that you may have other legal obligations under GDPR. Please review the European Union’s guidance and consult with your own legal counsel. Please remember that CAS tools are designed to facilitate compliance and do not relieve any particular publisher of its obligations under the law.

To indicate that your content treated as child-directed for purposes of COPPA or receive treatment for users in the European Economic Area (EEA) under the age of consent use: 
```js
CleverAdsSolutions.setTaggedAudience(1, successCallback, errorCallback) 
``` 
To indicate that your content treated as **not** child-directed use:
```js
CleverAdsSolutions.setTaggedAudience(2, successCallback, errorCallback) 
``` 
By default, the audience is unknown and the mediation ad network will work as usual. For reset state:
```js
CleverAdsSolutions.setTaggedAudience(0, successCallback, errorCallback) 
``` 

***
> **What’s Next?**  
> 
> - [Initialize SDK](Initialize-SDK)
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)