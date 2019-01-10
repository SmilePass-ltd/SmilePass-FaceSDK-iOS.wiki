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