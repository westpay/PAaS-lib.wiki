# Virtual Device

It is possible, to some extent, use the Android AVD virtual device when developing the PAaS application. One can use Westpay Payment Application simulator, that handles the PAaS library request/response, installed on the virtual device. But at some point one need to move the PAaS application to the physical device (payment terminal) to be able to properly test the PAaS application with the real Payment Application service and perform real transactions.
The Payment Application simulator does not require any configuration to handle requests from the PAaS application.

Below is the configuration parameters for the virtual device.
```
OS: Marshmallow, Android 6.0
API: 23
Resolution: 400x800 mdpi
```

| | |
|-|-|
|<img src="https://www.westpay.se/hubfs/02%20www/Developer/emulator.gif" alt="illustration" height="450"/>| You can download a pre-configured emulator from this [link](https://fs.westpay.se/9feff1e285ef)|


# Physical device

## Prepare the Payment Application service for PAaS application transactions

The Payment Application service needs to operate in POSAPP mode to be able to handle PAaS transactions.
To set the Payment Application service in POSAPP mode create the settings file **/sdcard/West/BIT_OW/LocalConfig/config.d/ApplicationMode**
Below is an example how to set the settings file **ApplicationMode**

```
:> adb shell echo "POSAPP" > /sdcard/West/BIT_OW/LocalConfig/config.d/ApplicationMode
```

The Payment Application service start the PAaS application by sending a broadcast to a specific package and class. Hence the Payment Application service needs to know the PAaS application package and class name. 

The package and class name of the PAaS application are provided to the Payment Application service by two settings files, **/sdcard/West/BIT_OW/LocalConfig/config.d/PosApplicationPackageName** and **/sdcard/West/BIT_OW/LocalConfig/config.d/PosApplicationClassName**.

Below is an example how to set the settings files **PosApplicationPackageName** and **PosApplicationClassName**

```
:> adb shell echo "[se.yourapp.package.name]" > /sdcard/West/BIT_OW/LocalConfig/config.d/PosApplicationPackageName

:> adb shell echo "[se.yourapp.package.class.name]" > /sdcard/West/BIT_OW/LocalConfig/config.d/PosApplicationClassName
```
