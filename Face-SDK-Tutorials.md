## Get Started

Before reading this tutorial, we assume you have integrated Face SDK to your Android application.
If you have not integrated it yet, please read [SDK Setup Guide](https://github.com/SmilePass-ltd/SmilePass-FaceSDK-Android/wiki/Face-SDK-Setup).


## Basic Setup-

### Step 1. Initialize SDK
Initialize Face SDK with a valid API Key by calling following method-
```java
AutoSelfie.init("{{API_KEY}}", this);
```
Your API key will be validated and the result will be sent in the callback.
The default server URL is the production URL.

If you want to set server base URL of different environment i.e. demo server during development time, you can pass it in second argument as follows:
```java
AutoSelfie.init("{{API_KEY}}", "{{SERVER_URL}}", this);
```

For example, to use our demo server, you can initialize the SDK as follows-
```java
AutoSelfie.init("{{API_KEY}}", "https://api-demo.smile-pass.com", this);
```
Where,
https://api-demo.smile-pass.com
is the SmilePass demo server URL.

To get API Key of demo server, contact [SmilePass](https://smile-pass.com/contact).

### Step 2. Implement validation callback
The second argument of `init()` method is callback listener. Implement `OnApiKeyValidatedListener`
and override the following method-
```java
@Override
    public void onApiKeyValidated(boolean isValidated, String params) {
        // your code here
    }
```
if `isValidated` is `false`, your API key validation has failed and details can be read from second argument `params` of this callback.
***

## Detect face and capture image

### Step 1. Configure required options
Face SDK has a configuration builder in which you can set required parameters as follows-
```java
private Configuration getConfiguration() {
        Set<LivenessAction> livenessActions = new HashSet<>();
        livenessActions.add(LivenessAction.BLINK);
        livenessActions.add(LivenessAction.SMILE);

        Configuration.Builder configBuilder = new Configuration.Builder()
                .setCameraFacing(CameraFacing.FRONT)
                .setLivenessActions(livenessActions)
                .setStrictnessMode(StrictnessMode.LENIENT)
                .showInstructionPopup(true)
                .setRandomizationOption(RandomizationOption.DONT_RANDOMIZE)
                .setNumOfActionsToRandomize(2);

        Configuration configuration = null;
        try {
            configuration = configBuilder.build();
        } catch (ClientException e) {
            e.printStackTrace();
        }
        return configuration;
    }
```

### Step 2. Start Camera
Set configuration object in `CameraBuilder` and start camera by calling `build()` method as follows-
```java
new AutoSelfie.CameraBuilder(context)
         .setConfiguration(getConfiguration())
         .build();
```
### Step 3. Get bitmap image
After capturing an image from auto selfie camera, you will get a result in `onActivityResult()` method.
The bitmap image can be taken as follows-
```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);
    if (resultCode == RESULT_OK) {
        if (requestCode == CameraActivity.RQ_CAPTURE_IMAGE) {
            try {
                Bitmap bitmap = BitmapFactory.decodeStream(context
                      .openFileInput(data.getStringExtra(AutoSelfie.FILE_NAME)));
             } catch (FileNotFoundException e) {
                    e.printStackTrace();
             }
        }
    }
}
```

## Configurations

Face SDK can be customized according to the needs of different requirements. The camera experience can be configured with the following options-

### Camera Facing
Following options can be used in `setCameraFacing(CameraFacing)` method-

| CameraFacing   |      Description      |
|----------|-------------|
| FRONT |  To open front camera of the device(default) |
| BACK |    To open back camera of the device   |

### Liveness Actions
You can specify which types of liveness action(s) you want from your users. Use
`setLivenessActions(Set<LivenessAction>) ` method and pass a set of liveness actions in parameter.
There are following liveness actions in `LivenessAction` enum.

| LivenessActions   |      Description      |
|----------|-------------|
| NONE |  If you do not need any liveness action |
| SMILE |    Detects smile gesture   |
| BLINK |    Detects blink gesture |
| LEFT_WINK |    Detects wink action of left eye   |
| RIGHT_WINK |    Detects wink action of right eye   |

This method is dependent on `setRandomizationOption(RandomizationOption)` method. RandomizationOption is described later in this document.

### Strictness Mode
| StrictnessMode   |      Description      |
|----------|-------------|
| LENIENT |  To detect liveness actions quickly(default) |
| STRICT |    To detect liveness actions with more accuracy   |


### Instructions Popup
You can set the following values in `showInstructionPopup(boolean)` method-

| Value   |      Description      |
|----------|-------------|
| `true` |  To show instructions popup to user before starting camera(default) |
| `false` |  To disable instructions popup   |


### Randomization Option
You can set the following values in `setRandomizationOption(RandomizationOption)` method-

| RandomizationOption   |      Description      |
|----------|-------------|
| DONT_RANDOMIZE |  To show liveness actions in the same order as provided(default) |
| FROM_LIST |  To shuffle liveness actions randomly which are provided in the list   |
| FROM_GIVEN_NUMBER | To shuffle randomly picked number of liveness actions provided in `setNumOfActionsToRandomize(int)` method |

If you set `FROM_GIVEN_NUMBER`, liveness actions passed in `setLivenessActions()` method will be ignored. The SDK will pick N number of liveness actions in random order, 
</br>where N is the integer passed in `setNumOfActionsToRandomize(int)` and
N must be greater than 0 and less than or equals to `AutoSelfie.getTotalLivenessActions()`.

## Examples
Following are some examples of different configurations for different scenarios-

1. If you don't need any liveness, use the following configuration-
```java
Configuration.Builder configBuilder = new Configuration.Builder()
        .setCameraFacing(CameraFacing.FRONT)
        .setLivenessActions(livenessActions)
        .setStrictnessMode(StrictnessMode.LENIENT)
        .showInstructionPopup(true);
```

2. If you want blink then smile, use the following configuration-
```java
Set<LivenessAction> livenessActions = new HashSet<>();
livenessActions.add(LivenessAction.BLINK);
livenessActions.add(LivenessAction.SMILE);

Configuration.Builder configBuilder = new Configuration.Builder()
        .setCameraFacing(CameraFacing.FRONT)
        .setLivenessActions(livenessActions)
        .setStrictnessMode(StrictnessMode.LENIENT)
        .setRandomizationOption(RandomizationOption.DONT_RANDOMIZE) //optional
        .showInstructionPopup(true);
```

3. If you want left wink, smile and right wink in randomly shuffled order, use the following configuration-
```java
Set<LivenessAction> livenessActions = new HashSet<>();
livenessActions.add(LivenessAction.LEFT_WINK);
livenessActions.add(LivenessAction.SMILE_ONLY);
livenessActions.add(LivenessAction.RIGHT_WINK);

Configuration.Builder configBuilder = new Configuration.Builder()
        .setCameraFacing(CameraFacing.FRONT)
        .setLivenessActions(livenessActions)
        .setStrictnessMode(StrictnessMode.LENIENT)
        .setRandomizationOption(RandomizationOption.FROM_LIST) // important
        .showInstructionPopup(true);
```

4. If you want any three randomly picked liveness actions out of 4, use the following configuration-
```java
Configuration.Builder configBuilder = new Configuration.Builder()
        .setCameraFacing(CameraFacing.FRONT)
        .setStrictnessMode(StrictnessMode.LENIENT)
        .setRandomizationOption(RandomizationOption.FROM_GIVEN_NUMBER) // important
        .setNumOfActionsToRandomize(3) // specify number here
        .showInstructionPopup(true);
```
