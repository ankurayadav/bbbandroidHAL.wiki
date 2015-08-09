#ADC API

This page contains native API functions for accessing ADCs of beaglebone black. Code of this API can be found in [adc.c](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/adc.c). Sample JNI wrapper functions can be found [here](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/jni_wrapper.c#L202).

###ADC API functions description
1. **uint32_t readADC(unsigned int channel)** : It takes ADC channel number as the input and reads its value using file system access and then returns its value.