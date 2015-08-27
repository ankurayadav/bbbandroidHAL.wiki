#I2C API

This page contains native API functions for accessing I2Cs of beaglebone black. Code of this API can be found in [i2c.c](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/i2c.c). Sample JNI wrapper functions can be found [here](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/jni_wrapper.c#L221).
Sample application for I2C can be found [here](https://github.com/ankurayadav/demoapps-bbbandroid/tree/master/app04-i2c)

###I2C API functions description
1. **int i2cOpenAdaptor(const uint8_t adaptorNumber)** : This function takes I2C adapter number as input and returns a file descriptor for accessing that I2C adapter.

**_Returns_** : If successful then I2C file descriptor is returned and if it fails then -1 is returned.

**_Example_** :
<pre><code>
int i2cFD = i2cOpenAdaptor(1); // This code opens i2c adapter 1 and returns a file descriptor to access it.
</pre></code>

2. **int i2cSetSlave(const int i2cFD, const uint8_t address)** : This takes I2C adapter file descriptor and address at which device is attached as input and sets slave for file descriptor using ioctl call. It returns 0 on success and -1 if it fails.

**_Returns_** : If successful then 0 is returned and if it fails then -1 is returned.

**_Example_** :
<pre><code>
int ret = i2cSetSlave(i2cFD, 0x53); // This code sets the device attached at that address as slave to i2c adaptor.
</pre></code>

3. **int i2cSetAddress(const int i2cFD, const uint8_t add)** : This is used by some other functions internally for random access of sensor registers. It takes file descriptor and random address as input to which file descriptor should point. It returns 0 if successful and -1 on fail.

**_Returns_** : 0 on success and -1 if it fails.

**_Example_** :
<pre><code>
int ret = i2cSetAddress(i2cFD, add); // It used to randomly access a register address.
</pre></code>

4. **int i2cWriteByte(const int i2cFD, const uint8_t add, const uint8_t byte)** : This function takes file descriptor, address of register to write and byte to be written as input and writes byte provided in the argument at the address provided. It returns 0 on success and -1 if it fails.

**_Returns_** : 0 on success and -1 if it fails.

**_Example_** :
<pre><code>
int ret = i2cWriteByte(i2cFD, (byte) 0x2d, (byte) 0x08); // It writes 0x08 at 0x2d address.
</pre></code>

5. **int i2cWriteBytes(const int i2cFD, const uint8_t add, const int length, const uint8_t *bytes)** : It takes i2c file descriptor, start address of registers to be written, length of data and array containing bytes of data as input. This function is used to write bytes provided in argument from the address provided to address+length continuously. It returns 0 on success and -1 if it fails.

**_Returns_** : 0 on success and -1 if it fails.

**_Example_** :
<pre><code>
byte value[] ={0x0b, 0x0c} ;
int ret = i2cWriteBytes(i2cFD, (byte) 0x31, 2, value); // It writes 2 bytes of data from address 0x31.
</pre></code>

6. **int i2cReadByte(const int i2cFD, const uint8_t add)** : It takes file descriptor and address of register from which data is to be read. It reads a byte from the address provided in input and returns the byte.

**_Returns_** : byte on success and -1 if it fails.

**_Example_** :
<pre><code>
int data = i2cReadByte(i2cFD, (byte) 0x32); // It reads register value at address 0x32
</pre></code>

7. **int i2cReadBytes(const int i2cFD, const uint8_t add, const int length, uint8_t *buff)** : It takes file descriptor, starting address of register from which data is to be read, length of data to be read and buffer to store the data as input. It is used to get 'length' number of bytes in 'buff' array from 'add' starting address. It returns 0 on success and -1 if it fails.

**_Returns_** : 0 on success and -1 if it fails.

**_Example_** :
<pre><code>
int[] value = new int[6];
int ret = i2cReadBytes(i2cFD,(byte) 0x32, 6, value); // It reads 6 bytes of data from address 0x32.
</pre></code>

8. **void i2cClose(const int i2cFD)** : For closing file descriptor.

**_Example_** :
<pre><code>
i2cClose(int i2cFD); // It closes i2c file descriptor.
</pre></code>

###Screenshot of I2C android application
![I2C app](https://github.com/ankurayadav/demoapps-bbbandroid/blob/master/app04-i2c/i2c.png?raw=true)

**Video Demonstration :** [![I2C app](http://img.youtube.com/vi/_ufNnegz7o0/0.jpg)](https://www.youtube.com/watch?v=_ufNnegz7o0)