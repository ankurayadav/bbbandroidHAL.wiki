#USB API

This page contains native API functions for accessing USB of beaglebone black. Code of this API can be found in [usb.c](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/usb.c). Sample JNI wrapper functions can be found [here](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/jni_wrapper.c#L554).
***Note :*** _This API using libusb library. It is only to demonstrate how libusb can be used, it does not contain all functionalities of libusb. _

###CAN API functions description
1. **ssize_t usbInit()** : It creates USB session and gets number of USB devices attached and then returns number of USB devices attached.
2. **int usbGetDevices(int ids[][8], unsigned char strings[][3][256])** : This function takes one 2D array to store IDs (bus, device, manufacturer and vendor) for each USB device and one 3D array to store path, manufacturer descriptor and vendor descriptor. It returns 0 if successful and -1 if it fails. It is only to demonstrate and develop lsusb kind of app. Similar functions can be made using libusb for other functionalities of USB.
3. **void usbClose()** : This function is used to close USB devices.