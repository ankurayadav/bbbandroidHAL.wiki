#SPI API

This page contains native API functions for accessing SPI of beaglebone black. Code of this API can be found in [spi.c](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/spi.c). Sample JNI wrapper functions can be found [here](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/jni_wrapper.c#L348).

###SPI API functions description
1. **int spiOpen(unsigned int bus, unsigned int device, uint32_t speed, uint8_t mode, uint8_t bpw)** : This function takes input bus number, device number, speed of device, mode of device and bits per word for the device and internally opens the file and sets speed mode and bits per word for the device and then returns the file descriptor.
2. **int spiTransfer(int spiFD, unsigned char tx[], unsigned char rx[], int len)** : This function takes input SPI file descriptor, tx buffer array to transmit data, rx buffer array to receive data and length of data to be transferred. It then transfers and receives data using ioctl function call. It returns 0 if successful and -1 if it fails. 
3. **unsigned char spiReadByte(int spiFD, unsigned int regAdd)** : It takes spi file descriptor and register address as input and returns the value present at that address.
4. **unsigned char* spiReadBytes(int spiFD, unsigned int len, unsigned int startAdd)** : It takes file descriptor, length of data to be read and starting address of register from which data is to be read and returns a pointer to the array of data bytes read. It is used to get 'length' number of bytes in array from 'startAdd' starting address.
5. **int spiWriteRegByte(int spiFD, unsigned int regAdd, unsigned char data)** : This function takes file descriptor, address of register to write and byte to be written as input and writes byte provided in the argument at the address provided.
6. **int spiWriteBytes(int spiFD, unsigned char data[], int len)** : It takes spi file descriptor , array of data to be written and length of data to be written as input. It writes length number of data bytes from the data buffer provided. 
7. **int spiSetMode(int spiFD, uint8_t mode)** : It takes file descriptor and mode as input and sets the mode provided in the argument to the device represented by file descriptor.
8. **int spiSetSpeed(int spiFD, uint32_t speed)** : It takes file descriptor and speed as input and sets the speed provided in the argument to the device represented by file descriptor.
9. **int spiSetBitsPerWord(int spiFD, uint8_t bpw)** : It takes file descriptor and 'bpw' bits per word as input and sets the bpw provided in the argument to the device represented by file descriptor. 
10. **void spiClose(int spiFD)** : For closing file descriptor.