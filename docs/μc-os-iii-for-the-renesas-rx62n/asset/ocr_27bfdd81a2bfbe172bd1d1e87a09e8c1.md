F5-4(7) The accelerometer is read by calling BSP functions found in the file BSP_ADXL345.C. There is a dedicated function to read each of the three axis: BSP_Accel_X_AxisRd(), BSP_Accel_Y_AxisRd() and BSP_Accel_Z_AxisRd(). As with the temperature sensor, these functions in turn call the BSP.C functions BSP_RIIC0_MasterRd() and BSP_RIIC0_MasterWr() functions to access the I²C bus.

F5-4(8) AppAccelTask() updates the LEDs as described in the introduction of this chapter.

The code for AppAccelTask() is shown in Listing 5-1 and is split into two parts.

```
static void AppAccelTask (void *p_arg)
{
    OS_ERR      err;
    CPU_FP32    angle_radians;
    CPU_FP32    angle_degrees;
    CPU_INT16U  accel_x_axis;
    CPU_INT16S  accel_y_axis;
    CPU_INT16S  accel_z_axis;
    CPU_FP32    x;
    CPU_FP32    y;
    CPU_FP32    z;
    CPU_FP32    sum_x2_y2;

    (void)&p_arg;

    angle_radians = 0.0f;
    angle_degrees = 0.0f;

    BSP_Accel_Init();                    (1)
    BSP_Accel_zerocal();                 (2)

    LED_Off(0);                          (3)

    while (DEF_ON) {                     (4)
        OSTimeDlyHMSM(0u, 0u, 0u, 100u,  (5)
                        OS_OPT_TIME_HMSM_STRICT,
                       &err);

        accel_x_axis = BSP_Accel_X_AxisRd();   (6)
        accel_y_axis = BSP_Accel_Y_AxisRd();
```