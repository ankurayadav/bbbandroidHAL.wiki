#BBBAndroidHAL

Base native code was downloaded from [packtpub](https://www.packtpub.com/books/content/support) website. This base code was developed by [Andrew Henderson](https://icculus.org/~hendersa/).

###Simple steps for making Android App using BBBAndroidHAL
1. Create a new Android project in eclipse.
2. Create a jni folder in the project directory.
3. Copy all the files from [bbbandroidHAL](https://github.com/ankurayadav/bbbandroidHAL) to you jni folder.
4. Make proper Android.mk and Application.mk file since the given [Android.mk](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/Android.mk) and [Application.mk](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/Application.mk) files are configured to generate binary code form C program so that we can test our logic before actually making the Android App. For simplicity I have already created [Android.mk](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/temp/Android.mk) and [Application.mk](https://github.com/ankurayadav/bbbandroidHAL/blob/master/jni/temp/Application.mk) files that can be directly used if you do not want to create one by yourself.
5. Call ndk-build of Android SDK from you jni directory.
6. Now you will be able use JNI interfaces in your Android java programs.
7. You can see [demo applications](https://github.com/ankurayadav/demoapps-bbbandroid) for you reference.

**Note :** If you want to use only few features of BBBAndroidHAL and do not want to compile all the necessary code then you will have to delete those files, and delete there references from Android.mk, bbbandroidHAL.h and jni_wrapper.h

**Youtube videos can be found here.**[![bbbandroidHAL](http://img.youtube.com/vi/3A9nzUyZhK0/0.jpg)](https://www.youtube.com/watch?v=3A9nzUyZhK0&list=PLDNV7JsQ-z7qSjSL-pHxOOhNqTjHKsa9R)