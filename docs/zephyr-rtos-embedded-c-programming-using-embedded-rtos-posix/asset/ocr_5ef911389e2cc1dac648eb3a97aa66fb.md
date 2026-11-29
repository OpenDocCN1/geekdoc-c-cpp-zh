# CHAPTER 9 UNDERSTANDING AND WORKING WITH THE DEVICETREE IN GENERAL AND SPI AND I2C IN PARTICULAR

```
#define LSM6DSL_DEVNAME         DT_LABEL(DT_INST(0, st_lsm6dsl))
void main(void) {
#ifdef CONFIG_LSM6DSL_TRIGGER
int cnt = 1;
#endif
#ifdef CONFIG_LSM6DSL_EXTO_LPS22HB
struct sensor_value temp, press;
#endif
#ifdef CONFIG_LSM6DSL_EXTO_LIS2MDL
struct sensor_value magn[3];
#endif
struct sensor_value accel[3];
struct sensor_value gyro[3];
const struct device *lsm6dsl =
device_get_binding(LSM6DSL_DEVNAME);
if (lsm6dsl == NULL) {
printf("Could not get LSM6DSL device\n");
return;
}
/* set LSM6DSL accel/gyro sampling frequency to 104 Hz */
struct sensor_value odr_attr;
odr_attr.val1 = 104;
odr_attr.val2 = 0;
if (sensor_attr_set(lsm6dsl, SENSOR_CHAN_ACCEL_XYZ,
SENSOR_ATTR_SAMPLING_FREQUENCY, &odr_attr) < 0) {
printk("Cannot set sampling frequency for
accelerometer\n");
return;
}
if (sensor_attr_set(lsm6dsl, SENSOR_CHAN_GYRO_XYZ,
SENSOR_ATTR_SAMPLING_FREQUENCY, &odr_
attr) < 0) {
```