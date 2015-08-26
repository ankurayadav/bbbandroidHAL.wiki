#ADC API

This page contains native API functions for accessing ADCs of beaglebone black. Code of this API can be found in [adc.c](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/adc.c). Sample JNI wrapper functions can be found [here](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/jni_wrapper.c#L202).
Sample application for ADC can be found [here](https://github.com/ankurayadav/demoapps-bbbandroid/tree/master/app03-adc)

###ADC API functions description
1. **int readADC(const unsigned int channel)** : It takes ADC channel number as the input and reads its value using file system access and then returns its value.

**_Returns_** : If successful then value of ADC channel is returned and if it fails then -1 is returned.

**_Example_** : 
<pre><code>
int value = readADC(5); //This code reads raw voltage value from adc channel 5.
</pre></code>

###Screenshot of ADC android application
![ADC app](https://github.com/ankurayadav/demoapps-bbbandroid/blob/master/app03-adc/adc.png?raw=true)

**Video Demonstration :** [![ADC app](http://img.youtube.com/vi/4AzY9mARTng/0.jpg)](https://www.youtube.com/watch?v=4AzY9mARTng)