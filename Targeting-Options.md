You can now easily tailor the way you serve your ads to fit a specific audience!  
You’ll need to inform our servers of the users’ details so the SDK will know to serve ads according to the segment the user belongs to.

Set user gender using the following method:
```js
CleverAdsSolutions.setUserGender(gender, successCallback, errorCallback)
```
`gender: 0 - Unknown Gender, 1 - Male, 2 - Female`

Set user age:
```js
CleverAdsSolutions.setUserAge(age, successCallback, errorCallback)
```
`age: limitation 1-99 and 0 is 'unknown' using the following method`