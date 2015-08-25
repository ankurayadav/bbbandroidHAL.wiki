#USB API

This page contains native API functions for accessing USB of beaglebone black. Code of this API can be found in [usb.c](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/usb.c). Sample JNI wrapper functions can be found [here](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/jni_wrapper.c#L554).
Sample application for USB can be found [here](https://github.com/ankurayadav/demoapps-bbbandroid/tree/master/app08-usb).
***Note :*** _This API using libusb library. It is only to demonstrate how libusb can be used, it does not contain all functionalities of libusb. _

###CAN API functions description
1. **ssize_t usbInit()** : It creates USB session and gets number of USB devices attached and then returns number of USB devices attached.

**_Returns_** : If successful then number of USB devices attached is returned and if it fails then -1 is returned.

**_Example_** :
<pre><code>
int count = usbInit(); // It creates USB session and returns number of usb devices attached.
</pre></code>

2. **int usbGetDevices(int ids[][8], unsigned char strings[][3][256])** : This function takes one 2D array to store IDs (bus, device, manufacturer and vendor) for each USB device and one 3D array to store path, manufacturer descriptor and vendor descriptor. It returns 0 if successful and -1 if it fails. It is only to demonstrate and develop lsusb kind of app. Similar functions can be made using libusb for other functionalities of USB.

**_Returns_** : 0 if successful and -1 if it fails.

**_Example_** :
<pre><code>
int ids[][] = new int[count][8];
byte strings[][][] = new byte[count][3][256];		
int ret = usbGetDevices(ids, strings); // It stores usb ids in ids array and description strings in strings array.
</pre></code>

3. **void usbClose()** : This function is used to close USB devices.

**_Example_** :
<pre><code>
usbClose(); // It closes usb session.
</pre></code>

###Screenshot of USB android application
![USB app](https://github.com/ankurayadav/demoapps-bbbandroid/blob/master/app08-usb/usb.png?raw=true)

**Video Demonstration :** [![USB app](http://img.youtube.com/vi/VcHFwHR4yEY/0.jpg)](https://www.youtube.com/watch?v=VcHFwHR4yEY)