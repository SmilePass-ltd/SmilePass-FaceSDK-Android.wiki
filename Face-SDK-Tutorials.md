## Get Started

Before reading this tutorial, we assume you have integrated Face SDK to your Android application.
If you have not integrated it yet, please read [SDK Setup Guide](https://github.com/SmilePass-ltd/SmilePass-FaceSDK-Android/wiki/Face-SDK-Setup).


## Basic Setup-

### Step 1. Initialize SDK
Initialize Face SDK with a valid API Key by calling following method-
```java
AutoSelfie.init("{{API_KEY}}", this);
```
Your API key will be validated and result will be sent in the callback.

### Step 2. Implement validation callback
The second argument of `init()` method is callback listener. Implement `OnApiKeyValidatedListener`
and override following method-
```java
@Override
    public void onApiKeyValidated(boolean isValidated, String params) {
        // your code here
    }
```
if `isValidated` is `false`, your API key validation is failed and details can be read from second argument `params` of this callback.
***
