#I2C API

This page contains native API functions for accessing I2Cs of beaglebone black. Code of this API can be found in [i2c.c](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/i2c.c). Sample JNI wrapper functions can be found [here](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/jni_wrapper.c#L221).

###I2C API functions description
1. **int i2cOpenAdaptor(uint8_t adaptorNumber)** : This function takes I2C adapter number as input and returns a file descriptor for accessing that I2C adapter.
2. **int i2cSetSlave(int i2cFD, uint8_t address)** : This takes I2C adapter file descriptor and address at which device is attached as input and sets slave for file descriptor using ioctl call. It returns 0 on success and -1 if it fails.
3. **int i2cSetAddress(int i2cFD, unsigned char add)** : This is used by some other functions internally for random access of sensor registers. It takes file descriptor and random address as input to which file descriptor should point. It returns 0 if successful and -1 on fail.
4. **int i2cWriteByte(int i2cFD, unsigned char add, unsigned char byte)** : This function takes file descriptor, address of register to write and byte to be written as input and writes byte provided in the argument at the address provided. It returns 0 on success and -1 if it fails.
5. **int i2cWriteBytes(int i2cFD, unsigned char add, int length, uint8_t *bytes)** : It takes i2c file descriptor, start address of registers to be written, length of data and array containing bytes of data as input. This function is used to write bytes provided in argument from the address provided to address+length continuously. It returns 0 on success and -1 if it fails.
6. **int i2cReadByte(int i2cFD, unsigned char add)** : It takes file descriptor and address of register from which data is to be read. It reads a byte from the address provided in input and returns the byte. It returns 0 on success and -1 if it fails.
7. **int i2cReadBytes(int i2cFD, unsigned char add, int length, uint8_t *buff)** : It takes file descriptor, starting address of register from which data is to be read, length of data to be read and buffer to store the data. It is used to get 'length' number of bytes in 'buff' array from 'add' starting address. It returns 0 on success and -1 if it fails.
8. **void i2cClose(int i2cFD)** : For closing file descriptor.