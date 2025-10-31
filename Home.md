Welcome to the homebridge-denon-tv wiki!

## Note
* For homebridge-denon-tv versions 3.6.0 and above the minimum required version of Homebridge is 1.3.x.
* If update to 3.15.0 need remove the accessory frome HomeKit app and add it again.

## Troubleshooting
* If for some reason the device is not displayed in HomeKit app try this procedure:
  * Using Homebridge UI:
    * Go to Homebridge Settings >> Reset Options >> Disconnect Bridge/Camera/TV/External Accessories.
    * Remove the AVR child bridge and the accessory, restart homebridge and try to add only accessory again.
  * Alternative method:
    * Go to `./homebridge/persist` macOS or `/var/lib/homebridge/persist` for RPI.
    * Remove `AccessoryInfo.xxx` file which contain Your device data: `{"displayName":"AV Receiver"}`.
    * Next remove `IdentifierCashe.xxx` file with same name as `AccessoryInfo.xxx`.
    * Restart Homebridge and try add it to the HomeKit app again.

### Adding to HomeKit
* Each accessory needs to be manually paired. 
  * Open the Home <img src='https://user-images.githubusercontent.com/3979615/78010622-4ea1d380-738e-11ea-8a17-e6a465eeec35.png' width='16.42px'> app on your device. 
  * Tap the Home tab, then tap <img src='https://user-images.githubusercontent.com/3979615/78010869-9aed1380-738e-11ea-9644-9f46b3633026.png' width='16.42px'>. 
  * Tap *Add Accessory*, and select *I Don't Have a Code, Cannot Scan* or *More options*. 
  * Select Your accessory (not the bridge) and press add anyway. 
  * Enter the PIN or scan the QR code, this can be found in Homebridge UI or Homebridge logs.
  * Complete the accessory setup.

## Limitations
* That maximum Services for 1 accessory is 100. If Services > 100, accessory stop responding.
* To solve this problem the plugin counts the number of Services and not allow add more as 100.
* If You have configured more as 100 Services some inputs or buttons will not be available in the HomeKit app.
* The Services in this accessory are:
  * Information, 1 service.
  * Speaker, 1 service.
  * Lightbulb, 1 service.
  * Fan, 1 service.
  * Television, 1 service.
  * Sensors, each sensor is 1 service.
  * Inputs, each input is 1 service.
  * Buttons, each button is 1 service.

## [What's New](https://github.com/grzegorz914/homebridge-denon-tv/blob/main/CHANGELOG.md)

## Development
Please feel free to create a Pull request and help in development. It will be highly appreciated.

