#CAN API

This page contains native API functions for accessing CAN of beaglebone black. Code of this API can be found in [can.c](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/can.c). Sample JNI wrapper functions can be found [here](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/jni_wrapper.c#L430).

###CAN API functions description
1. **int canOpenRaw(const char *port)** : This function takes port string as input and returns the file descriptor. If it fails then it returns -1.
2. **unsigned char* canReadBytes(int fd, int *length)** : This functions takes file descriptor and length of data to be read as input and returns the pointer to the array of data bytes read. If no data is read then NULL pointer is returned.
3. **int canSendBytes(int canFD, unsigned int no_bytes, unsigned char data[])** : This function takes can file descriptor, number of bytes and array of data to be transferred as input and writes given number of bytes of data from data buffer. It returns number of bytes successfully written to CAN device. 
4. **void canClose(int canFD)** : This function is used to close CAN file descriptor.