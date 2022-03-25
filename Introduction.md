
# What is PAaS?
**Payment Application as Service (PAaS) is Westpay´s method of enabling you to run your own Android app directly on our payment terminals.**

<br>
<img align="left" src="https://www.westpay.se/hubfs/02%20www/Developer/customApp.png">
<br>

* **You** are in charge of your own development, meaning that you build, debug, test, maintain, troubleshoot and compile your own code.

* **Westpay** maintain the API that gives you access to payments and the non-native android hardware like the printer, card-reader and low-level settings.

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

## How can this be used and what are the limits?
To keep thing simple we try limit you as little as possible whenever possible.
We make sure to protect the PCI-related parts and supply you with a set of functions via a lib that can be used to perform secure payment transactions. 

Some of the solutions you could build with PAaS includes:
* Merge your POS application directly into the payment terminal, creating an all-in-one solution.
* Create your own restaurant solution with pay@table support
* Build an app with support for your already existing protocol to be use between the terminal and your software

You can read more about the limits [here](/westpay/PAaS-lib/wiki/Limitations) 

<br>
<br>
<br>

***

## The process
To make things manageable on your, and our end, we have set up a a few steps and guidelines that is good to know about

### 1. Development

* **You** build your App in the IDE and language you prefer according to your own pipeline. 
* _**Westpay**_ will offer tips and guidance if you are developing your app as part of a Westpay project. If not then you are always welcome to send your questions to our support team over at support.westpay.se

### 2. Deployment
* **You** compile your application as a .APK file and send this to your contact person at Westpay.
* _**Westpay**_ validates the APK and reviews the manifest file.
* _**Westpay**_ will if the content is approved sign the APK for use in production. This is done once per week (Wednesdays) and the delivery to Westpay must be made before 12:00 (GMT+1) each week to make it before the cutoff.
* _**Westpay**_ will if no other info is communicated, make the package available via Westpay Access no later than 24h after the delivery cutoff time.

### 3. Production
* **You** are responsible to create and maintain the updates for your terminals via Westpay Access and of triggering the updates locally on the terminal(s).
* **You** are responsible of supplying Westpay with adequate information like logs upon support requests.
* _**Westpay**_ is responsible for the parameters used by the Payment Application that is required for card payments.