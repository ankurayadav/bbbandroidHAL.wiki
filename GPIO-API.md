#GPIO API

This page contains native API functions for accessing GPIOs of beaglebone black. Code of this API can be found in [gpio.c](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/gpio.c). Sample JNI wrapper functions can be found [here](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/jni_wrapper.c#L27).
Sample application for GPIO can be found [here](https://github.com/ankurayadav/demoapps-bbbandroid/tree/master/app01-gpio)

###GPIO API functions description
1. **int openGPIO(const int useMmap)** : This function takes parameter input useMmap to take choice if you want to use Memory Map to access GPIO or to access it using file system. If using memory map then a proper file descriptor is set. If openGPIO() is successful then 0 is returned and if it fails then 1 is returned.

**_Returns_** : If successful then 0 is returned and if it fails then 1 is returned.

**_Example_** : 
<pre><code>
int ret = openGPIO(0); // This code is used open GPIO using Memory Mao of using file system.
</pre></code>

2. **int readGPIO(const unsigned int header, const unsigned int pin)** : It takes input GPIO header and pin and reads its value after opening its file. If Memory Map is used then proper bit value is read using the file descriptor initialized in openGPIO() function call. Proper bit positions for all the GPIOs are present in GPIOBit_t arrays of each [P8](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/gpio.c#L43) and [P9](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/gpio.c#L92) header.

**_Returns_** : 1 if read 1 and 0 if read 0.

**_Example_** : 
<pre><code>
int value = readGPIO(9, 27); //This code is used to read GPIO 27 on P9 header.
</pre></code>

3. **int writeGPIO(const unsigned int header, const unsigned int pin, const unsigned int value)** : It takes input GPIO header, pin and value that is required to be set on GPIO after opening corresponding GPIO file. If Memory Map is used then proper bit value is set using the file descriptor initialized in openGPIO() function call. Proper bit positions for all the GPIOs are present in GPIOBit_t arrays of each [P8](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/gpio.c#L43) and [P9](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/gpio.c#L92) header.

**_Returns_** : 0 if successfull and 1 if it fails.

**_Example_** :
<pre><code>
writeGPIO(9, 11, 1); // This code is used to write GPIO bit to 1 on 11 pin of P9 header.
</pre></code>

4. **void closeGPIO(void)** : If GPIO was initialized and usingMmap is set then closeGPIO() close the file descriptor used to accessing GPIO using memory map. 

**_Example_** :
<pre><code>
closeGPIO(); // This code is used to close GPIO file descriptor.
</pre></code>

###Screenshot of GPIO android application
![GPIO app](https://github.com/ankurayadav/demoapps-bbbandroid/blob/master/app01-gpio/gpio.png?raw=true)

**Video Demonstration :** [![GPIO app](http://img.youtube.com/vi/kClZ9tXeJV4/0.jpg)](https://www.youtube.com/watch?v=kClZ9tXeJV4)