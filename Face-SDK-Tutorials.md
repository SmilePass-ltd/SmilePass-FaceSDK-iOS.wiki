# Initialization
### Step 1. Instantiate SmilePassFaceDetector object

You can create an object of `SmilePassFaceDetector` like this :

    let faceDetector = SmilePassFaceDetector(accessKey: "API_KEY", withCameraDelegate: self)

Here the initializers method will take `accessKey` as a parameter to validate the API key. You also need to confirm `SmilePassFaceDetectorDelegate`

After creating the object of `SmilePassFaceDetector` you need to present the Camera to automatically capture selfie like this 

    cam.presentViewController(onViewController: self, smilePassFaceDetectorConfig: faceDetectorConfig, completion: { (error) in
            if error != nil {
               print(error)
            }
    })

The above method will take 2 parameters. One is the object of `UIViewController` on which you need to present the camera and another one is the object of `SmilePassFaceDetectorConfig`

### SmilePassFaceDetectorConfig
`SmilePassFaceDetectorConfig` class takes various configuration parameters. Below are configurable parameters defined in `SmilePassFaceDetectorConfig` class :

`livenessAction` takes an `array` of various liveness actions which are asked to performed by the user. For example if you want user to perform Blink and Smile then pass that array like this - `[blinkOnly, smileOnly]`

`strictnessMode` is an enum which takes either `lenient` or `strict` value. Default value is `.lenient`.

`cameraFacing` is an enum which takes either `front` or `back` value. This parameter is to define whether you want to open front or back of camera. Default value is `.front`.

`showInstructions` is a boolean value which is used for showing the instruction to user. Default value is `false`.

`randomizationOption` is an enum of `RandomizationOption`. This variable is used for randomizing the liveness actions.

`numOfLivenessActionsToRandomize` this variable is used for defining the number of liveness actions which you want to be performed by the user. This variable is used only when you pass `randomizationOption` as `fromGivenNumber`

`baseURL` this variable is used for defining the server URL, if you want to set server base URL of different environment, e.g. demo server during development time. The default server URL is the production URL.

For example, to use our demo server, you can pass `baseURL` as follows-

    config.baseURL = "https://api-demo.smile-pass.com"

Where, https://api-demo.smile-pass.com is the SmilePass demo server URL.

To get API Key of demo server, contact [SmilePass](https://smile-pass.com/contact)

# Configurations
Face SDK can be customized according to the needs of different requirements. The camera experience can be configured with the following options-

### Camera Facing
Following options can be used in cameraFacing method-

| CameraFacing | Description |
|-------------|--------|
| front | To open front camera of the device(default)
| back | To open back camera of the device

### Liveness Actions
You can specify which types of liveness action(s) you want from your users. Use `livenessAction array` and pass an array of liveness actions in parameter. There are following liveness actions in `LivenessAction` enum.

| LivenessAction | Description |
|-------------|--------|
| none | If you do not need any liveness action
| smileOnly | Detects smile gesture
| blinkOnly | Detects blink gesture
| leftWink | Detects wink action of left eye
| rightWink | Detects wink action of right eye

This method is dependent on `randomizationOption` variable. `RandomizationOption` is described later in this document.

### Strictness Mode

| StrictnessMode | Description |
|-------------|--------|
| lenient | To detect liveness actions quickly(default)
| strict | To detect liveness actions with more accuracy

### Instructions Popup
You can set the following values in `showInstructions` variable -

| Value | Description |
|-------------|--------|
| true | To show instructions popup to user before starting camera
| false | To disable instructions popup(default)

### Randomization Option
You can set the following values in `randomizationOption` method-

| RandomizationOption | Description |
|-------------|--------|
| none | If you do not need any liveness action
| dontRandomize | To show liveness actions in the same order as provided(default)
| fromList | To shuffle liveness actions randomly which are provided in the list
| fromGivenNumber | To shuffle randomly picked number of liveness actions provided in `numOfLivenessActionsToRandomize` method

# Examples

Following are some examples of different configurations for different scenarios-

1. If you don't need any liveness, use the following configuration-

       let faceDetectorConfig = SmilePassFaceDetectorConfig()
       faceDetectorConfig.randomizationOption = .none

2. If you want blink then smile, use the following configuration-

       let faceDetectorConfig = SmilePassFaceDetectorConfig()
       faceDetectorConfig.livenessAction = [blinkOnly, smileOnly]
       faceDetectorConfig.randomizationOption = .dontRandomize

3. If you want left wink, smile and right wink in randomly shuffled order, use the following configuration-
 
       let faceDetectorConfig = SmilePassFaceDetectorConfig()
       faceDetectorConfig.livenessAction = [leftWink, smileOnly, rightWink]
       faceDetectorConfig.randomizationOption = .fromList

4. If you want any three randomly picked liveness actions out of 4, use the following configuration-

       let faceDetectorConfig = SmilePassFaceDetectorConfig()
       faceDetectorConfig.randomizationOption = .fromGivenNumber
       faceDetectorConfig.numOfLivenessActionsToRandomize = 3

now to open the camera with the above configurations pass `faceDetectorConfig` variable in 

    cam.presentViewController(onViewController: self, smilePassFaceDetectorConfig: faceDetectorConfig, completion: { (error) in
            if error != nil {
               print(error)
            }
    })