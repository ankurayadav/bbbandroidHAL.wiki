#I2C API

This page contains native API functions for accessing I2Cs of beaglebone black. Code of this API can be found in [i2c.c](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/i2c.c). Sample JNI wrapper functions can be found [here](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/jni_wrapper.c#L221).

###I2C API functions description
1. **int i2cOpenAdaptor(uint8_t adaptorNumber)** : This function takes I2C adapter number as input and returns a file descriptor for accessing that I2C adapter.
2. **int i2cSetSlave(int i2cFD, uint8_t address)** : This takes I2C adapter file descriptor and address at which device is attached as input and sets slave for file descriptor using ioctl call.
3. **int i2cSetAddress(int i2cFD, unsigned char add)** : This is used by some other functions internally for random access of sensor registers. It takes file descriptor and random address to which file descriptor should point.
4. **int i2cWriteByte(int i2cFD, unsigned char add, unsigned char byte)** : This function is used to write byte provided in the argument at the address provided.
5. **int i2cWriteBytes(int i2cFD, unsigned char add, int length, uint8_t *bytes)** : This function is used to write bytes provided in argument from the address provided to address+length continuously.
6. **int i2cReadByte(int i2cFD, unsigned char add)** : It reads a byte from the address provided in input and returns the byte.
7. **int i2cReadBytes(int i2cFD, unsigned char add, int length, uint8_t *buff)** : It is used to get 'length' number of bytes in 'buff' array from 'add' starting address.
8. **void i2cClose(int i2cFD)** : For closing file descriptor.