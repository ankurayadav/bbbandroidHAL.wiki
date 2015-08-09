#GPIO API

This page contains native API functions for accessing GPIOs of beaglebone black. Code of this API can be found in [gpio.c](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/gpio.c). Sample JNI wrapper functions can be found [here](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/jni_wrapper.c#L27).

###GPIO API functions description
1. **int openGPIO(const int useMmap)** : This function takes parameter input useMmap to take choice if you want to use Memory Map to access GPIO or to access it using file system. If using memory map then a proper file descriptor is set. If openGPIO() is successful then 0 is returned and if it fails then 1 is returned.
2. **int readGPIO(const unsigned int header, const unsigned int pin)** : 
3. **int writeGPIO(const unsigned int header, const unsigned int pin, const unsigned int value)** : 
4. **void closeGPIO(void)** : If GPIO was initialized and usingMmap is set then closeGPIO() close the file descriptor used to accessing GPIO using memory map. 