# PAaS Tutorial

## Virtual Device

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


## Physical device

### Prepare the Payment Application service for PAaS application transactions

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


## User guide

### Launch of PAaS application

Due to external requirements (PCI, Card brands etc) we have had to lock down the Android system. Due to this the terminal user (merchant) will not be able to manually start any applications. 

So to enable auto-start of the application a Android broadcast receiver ([https://developer.android.com/reference/android/content/BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver)) needs to be implemented. 

The responsibility for the broadcast receiver is to listen for the Intent with action **se.westpay.intents.START_APP** sent by the Payment Application service when the Payment Application Service wants to start the Application. When the Intent is detected in the broadcast receiver the application should start the application main Activity.

Example of an broadcast receiver.
````
/**
 * StartupReceiver responsible for starting the [Application].
 */
class StartupReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, incomingIntent: Intent) {
        if ("se.westpay.intents.START_APP" === incomingIntent.action) {
            val intent = context.packageManager
                .getLaunchIntentForPackage(APPLICATION_PACKAGE)
            if (intent != null) {
                intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK
                context.startActivity(intent)
            } else {
                _log.write("Failed to start POS Application", LogLevel.Error)
            }
        }
    }
}
````

### Instantiate PAaS library

It is very likely that the PAaS library needs to be accessible in different contexts. One solution to this is to extend the Android Application class https://developer.android.com/reference/android/app/Application and create an instance of the CarbonTerminal PAaS library class in the extended Application class. 

Below is an example of this.
```
class MyApplication : Application() {

    companion object {
        lateinit var paasAppLib : CarbonTerminal
    }

    override fun onCreate() {
        super.onCreate()
        paasAppLib = CarbonTerminal()
    }
}
```

### Basic payment

**Step 1**

Before one can start to use the PAaS library functions, the PAaS library needs to be provided with an **android.content.Context** (https://developer.android.com/reference/android/content/Context). This is done using the PAaS library function **register**

```
/**
 * Registers the payment terminal, which involves creating resources needed by the terminal API.
 * @param context android.content.Context.
 * @throws IllegalArgumentException if context is null.
 */
 public void register(Context context)
```

**Step 2**

After a successful register call, the Payment Application service need to be setup and ready to be able to handle transaction requests from the PAaS application.
This is done by performing the **initialise** call.

```
/**
 * Initialises the payment terminal. Before the payment terminal can be used to process
 * transactions, it has to be initialised. The initialisation process includes contacting the
 * payment processor and downloading the current terminal settings.
 * <p/>
 * This method returns immediately but the initialisation result is returned in the response
 * callback. The initialisation takes a little time, from a few seconds to a couple of minutes,
 * depending on network availability and if there are new settings or updates to process.
 * <p/>
 * The initialisation is done in the background. The payment application will not take over
 * the screen during this time.
 *
 * @param settings     The settings for the payment terminal.
 * @param response     A callback that will be called with the result of the initialisation.
 * @param notification Optional. A callback that will be called for different events.
 * @return <code>true</code> if the request was sent successfully, otherwise <code>false</code>.
 * Note that this does not indicate the success or failure of the initialisation.
 * If no <code>InitialisationResponseHandler</code> is provided the method will return false.
 */
 boolean initialise(TerminalSettings settings,
                    InitialisationResponseHandler response,
                    NotificationHandler notification);
```

The **initialise** function will not result in the Payment Application service taking over the display. So bringing the PAaS application to front of the Activity back stack is not needed when performing the **initialise** call.

The second argument to the **initialise** function is a **InitialisationResponseHandler**. The PAaS application needs to define and implement a **InitialisationResponseHandler** that handles the response from the **initialise** call.

Implement **NotificationHandler** is optional. The **NotificationHandler** provide notifications during logon to authorization server, performing transaction, etc. Important when receiving notifications is that the PAaS application does not bring it self to the front of the Activity back stack, since this will disturb the work of the Payment Application service. 

**Step 3**

After a successful  **initialise** call, one can start to perform transactions.
A payment transaction is performed by the **doTransaction** function.

```
/**
 * Performs a transaction. A transaction request is passed to the payment application which will
 * process the transaction. At the end of the transaction, regardless of outcome, the result
 * is passed back to the POS application using the response callback.
 * 
 *  The payment application will take over the screen during the transaction. At the end of
 *  the transaction, when the response callback is called, the POS application has to start
 *  the appropriate activity to take the screen back.
 * 
 * It is very important that the POS application remains inactive during a transaction. If
 * the payment application loses focus during a transaction, the transaction will be aborted.
 * The API will refuse to process new request while there is an active transaction.
 *
 * @param transaction The details of the transaction.
 * @param response    A callback that will be called with the result of the transaction.
 * @param cardCheck   Optional.
 * @return <code>true</code> if the request was sent successfully,
 * otherwise <code>false.</code>. Note that this does not indicate the
 * success or failure of the transaction.
 * If no <code>TransactionResponseHandler</code> is provided the method will return false.
 */
 boolean doTransaction(TransactionRequest transaction,
                        TransactionResponseHandler response,
                        CardVerificationHandler cardCheck);
```

When calling the **doTransaction** function the Payment Application service will bring it self to the front of the Activity back stack, thus take over the display. This means that the PAaS application should not bring it self to the Activity back stack until it receives the response in the **TransactionResponseHandler** callback.

The second argument to the **doTransaction** function is a **TransactionResponseHandler**. The PAaS application needs to define and implement a **TransactionResponseHandler** that handles the response from the **doTransaction** call. 

Implement **CardVerificationHandler** is optional. The **CardVerificationHandler** provide the PAaS application with information about e.g. a loyalty card has been detected.