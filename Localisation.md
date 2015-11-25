### Currently supported languages
* Arabic
* Danish
* German
* English
* Spanish (Mexico)
* Spanish
* Finnish
* French
* Hebrew
* Hindi (India)
* Indonesian
* Italian
* Japanese
* Portuguese (Portugal)
* Portuguese
* Russian
* Chinese (Simplified)
* Chinese (Traditional)
* Dutch
* Dutch (Netherlands)
* Swedish

`CTAssetsPicker.strings` contains strings used in the picker. It will be included in `CTAssetsPickerController.bundle` automatically if you add the picker to your project by CocoaPods. You might add new translation accordingly.

Please note that you have to add the new translation to the LaunchScreen.xib in the demo app in order to make it work. (I'm not sure the reasons behind but the translation won't be shown if there are no translated files in the demo app bundle; even the pod has that translations.)

PR is always welcomed if you add or fix translation to the picker.