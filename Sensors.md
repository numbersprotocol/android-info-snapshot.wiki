# Sensor HAL

[`hardware/sensor.h`](https://android.googlesource.com/platform/hardware/libhardware/+/master/include/hardware/sensors.h) defines the sensor types.

# Get Sensor List in Your Mobile

Method 1: `adb shell dumpsys sensorservice`

Method 2: Call the [`getSensorList`](https://developer.android.com/reference/android/hardware/SensorManager#getSensorList(int)) function

Thanks for [Hank](https://github.com/hankchiuhc)'s sharing.