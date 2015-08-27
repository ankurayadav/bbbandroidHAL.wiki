#CAN API

This page contains native API functions for accessing CAN of beaglebone black. Code of this API can be found in [can.c](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/can.c). Sample JNI wrapper functions can be found [here](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/jni_wrapper.c#L394).
Sample application for CAN can be found [here](https://github.com/ankurayadav/demoapps-bbbandroid/tree/master/app07-can)

###CAN API functions description
1. **int canOpenRaw(const char *port)** : This function takes port string as input and returns the file descriptor. If it fails then it returns -1.

**_Returns_** : If successful then CAN file descriptor after opening socket is returned and if it fails then -1 is returned.

**_Example_** : 
<pre><code>
String port = "vcan0";
int canFD = canOpenRaw(port); // This code opens vcan0 and returns a file descriptor to access it.
</pre></code>

2. **unsigned char* canReadBytes(const int fd, int *length)** : This functions takes file descriptor and length variable to store length of bytes read as input and returns the pointer to the array of data bytes read. If no data is read then NULL pointer is returned.

**_Returns_** : The pointer to the array of data bytes read. If no data is read then NULL pointer is returned.

**_Example_** : 
<pre><code>
byte[] receive;
receive = canReadBytes(canFD, length); // This code reads bytes from the opened devices and returns the pointer to the array of data bytes read. 
</pre></code>

3. **int canSendBytes(const int canFD, const int no_bytes, const uint8_t data[])** : This function takes can file descriptor, number of bytes and array of data to be transferred as input and writes given number of bytes of data from data buffer. It returns number of bytes successfully written to CAN device.

**_Returns_** : number of bytes successfully written to CAN device.

**_Example_** : 
<pre><code>
EditText et = (EditText)findViewById(R.id.editText1);
byte[] send =  et.getText().toString().getBytes();
int ret = canSendBytes(canFD, length, send); // This code is used to send bytes to can device.
</pre></code>

4. **void canClose(const int canFD)** : This function is used to close CAN file descriptor.

**_Example_** : 
<pre><code>
canClose(canFD); //This code is used to close the file descriptor of can device.
</pre></code>

###Screenshot of CAN android application
![CAN app](https://github.com/ankurayadav/demoapps-bbbandroid/blob/master/app07-can/can.png?raw=true)

**Video Demonstration :** [![CAN app](http://img.youtube.com/vi/OmDzoUVwoxU/0.jpg)](https://www.youtube.com/watch?v=OmDzoUVwoxU)