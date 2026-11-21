# Listing 4-4. C Manually Created JNI Code for Test Methods with Array Arguments

```
JNIEXPORT jdouble JNICALL Java_saDouble1
(JNIEnv * env, jclass cls, jdoubleArray _a1)
{
  jdouble firstElement;
  jdouble *a1 = (*env)->GetDoubleArrayElements(env, _a1, 0);
  firstElement = a1[0];
  (*env)->ReleaseDoubleArrayElements(env, _a1, a1, JNI_ABORT); //no changes, don't copy back
  return firstElement;
}

JNIEXPORT jdouble JNICALL Java_saDouble2
(JNIEnv * env, jclass cls, jdoubleArray _a1, jdoubleArray _a2, jint n)
{
  jdouble firstElement;
  jdouble *a1 = (*env)->GetDoubleArrayElements(env, _a1, 0);
  jdouble *a2 = (*env)->GetDoubleArrayElements(env, _a2, 0);
  firstElement = a1[0];
  (*env)->ReleaseDoubleArrayElements(env, _a2, a2, JNI_ABORT); //no changes, don't copy back
  (*env)->ReleaseDoubleArrayElements(env, _a1, a1, JNI_ABORT); //no changes, don't copy back
  return firstElement;
}

JNIEXPORT jdouble JNICALL Java_saDouble2rw
(JNIEnv * env, jclass cls, jdoubleArray _a1, jdoubleArray _a2, jint n)
{
  jdouble *a1 = (*env)->GetDoubleArrayElements(env, _a1, 0);
  jdouble *a2 = (*env)->GetDoubleArrayElements(env, _a2, 0);
  int i;
  for (i = 0; i<n; i++)
  {
    a2[i] = a1[i];
  }
  double firstElement = a1[0];
  (*env)->ReleaseDoubleArrayElements(env, _a2, a2, 0); // 0= copy back and free
  (*env)->ReleaseDoubleArrayElements(env, _a1, a1, JNI_ABORT); //no changes, don't copy back
  return firstElement;
}
```

# 4.1.2 Java Native Access

Java Native Access is much easier than JNI. The developer has to know the method signatures for the called C methods and then write a Java class that matches the API. The matching Java class for the tests here is shown in Listing 4-5. Note that the JNAerator™ tool can also be used to generate the Java class from the C .h file for JNA. For the JNA tests done here, the class was written by hand.

With this class defined, it is processed at run time by the JNA library to dynamically generate the required native glue code. The developer does not have to build and distribute a platform-specific native library. However, the price paid for this type of platform independence is speed, as will be seen below.