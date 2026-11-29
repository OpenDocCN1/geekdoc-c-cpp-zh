

为接口配置所需的任意数量的网络参数集。代码构建并加载到目标后，目标将针对每个配置的地址响应 ICMP Echo（ping）请求。

AppTaskStart() 调用 AppHTTPS_Init() 来初始化并启动 HTTP 服务器模块，前提是 TCP/IP 堆栈初始化已成功。AppHTTPS_Init() 的代码如清单 8-4 所示。

```c
static void AppHTTPS_Init(void)
{
    CPU_BOOLEAN cfg_success;

    cfg_success = HTTPs_Init();
    APP_TEST_FAIL(cfg_success, DEF_OK);

    cfg_success = App_FS_Init();
    APP_TEST_FAIL(cfg_success, DEF_OK);

    cfg_success = App_FS_AddFile((CPU_CHAR *)"STATIC_INDEX_HTML_NAME",
                                (CPU_CHAR *)"index.html",
                                (CPU_FNCT_PTR) &Static_Index_HTML,
                                (CPU_INT32U) STATIC_INDEX_HTML_LEN);
    APP_TEST_FAIL(cfg_success, DEF_OK);

    cfg_success = App_FS_AddFile((CPU_CHAR *)"STATIC_LOGO_GIF_NAME",
                                (CPU_CHAR *)"logo.gif",
                                (CPU_FNCT_PTR) &Static_Logo_GIF,
                                (CPU_INT32U) STATIC_LOGO_GIF_LEN);
    APP_TEST_FAIL(cfg_success, DEF_OK);

    BSP_Temp_Init();
    App_TempSensorUpdate();
}
```

### 清单 8-4 AppHTTPS_Init()

- 8-4(1) HTTPS_Init() 启动 HTTP 服务器。
- 8-4(2) Apps_FS_Init() 初始化文件系统。HTTP 服务器需要文件系统来提供网页。在此示例中，文件系统配置为使用加载到闪存中的静态页面。
- 8-4(3) INDEX.HTML 文件随示例一起编译并加载到闪存中。Apps_FS_AddFile() 加载此文件以供 HTTP 服务器使用。这样做是为了节省 RAM 空间。在此处理器上，如同许多微控制器一样，闪存通常比 RAM 大得多。
- 8-4(4) 此示例的 INDEX.HTML 网页使用名为 logo.gif 的图像，该图像也随应用程序一起编译并加载到闪存中。Apps_FS_AddFile() 加载此文件以供 HTTP 服务器使用。
- 8-4(5) 网页显示板载温度传感器的温度，因此初始化温度传感器。
- 8-4(6) 更新温度传感器的值。

为此示例构建的网页显示 µC/OS-III 和 µC/TCP-IP 版本号。尽管这两个值是固定的，但 µC/HTTPS 允许显示动态值。在此示例中，网页使用 YRD-KRX62N 开发板上的温度传感器，并以华氏度和摄氏度显示温度。

为了使网页能够与嵌入式目标发送和接收数据，应用程序中需要定义两个附加函数。它们都位于 APP_HTTP.C 中。第一个函数是 HTTPS_ValReq()。HTTPS_ValReq() 是必须在应用程序中实现的回调函数，并应返回插入 HTML 页面中的标记对应的值。标记以 ${TOKEN} 的形式添加到 HTML 页面中。标记用于从嵌入式目标获取可变数据并将其发送到网页。以下清单描述了此回调函数。

```c
CPU_BOOLEAN HTTPS_ValReq (CPU_CHAR *p_tok,
                          CPU_CHAR **p_val)
{
    static CPU_CHAR val_buf[HTTPs_VAL_REQ_BUF_LEN];                (1)
#if (LIB_VERSION > 126u)
    CPU_INT32U ver;
#elif (LIB_STR_CFG_FP_EN == DEF_ENABLED)
    CPU_FP32 ver;
#endif
    OS_TICK os_time_tick;
#if (LIB_STR_CFG_FP_EN == DEF_ENABLED)
    CPU_FP32 os_time_sec;
#else
    CPU_INT32U os_time_sec;
    CPU_INT32U os_time_ms;
    CPU_SIZE_T os_time_len;
#endif
    OS_ERR os_err;

    (void)Str_Copy((void *)&val_buf[0], "********");
    *p_val = &val_buf[0];                                                (2)

    if (Str_Cmp(p_tok, "OS_VERSION") == 0) {   /* ---- OS VALUES ---- */ (3)
#if (LIB_VERSION > 126u)                                          (4)
#if (OS_VERSION > 30000u)
    ver = OS_VERSION / 10000;
    (void)Str_FmtNbr_Int32U(ver, 2, DEF_NBR_BASE_DEC, '.', DEF_NO, DEF_NO, &val_buf[0]);
    val_buf[2] = '.';
    ver = (OS_VERSION / 100) % 100;
    (void)Str_FmtNbr_Int32U(ver, 2, DEF_NBR_BASE_DEC, '0', DEF_NO, DEF_NO, &val_buf[3]);
    val_buf[5] = '.';
    ver = (OS_VERSION / 1) % 100;
    (void)Str_FmtNbr_Int32U(ver, 2, DEF_NBR_BASE_DEC, '0', DEF_NO, DEF_YES, &val_buf[6]);
    val_buf[8] = '\0';
#else
    ver = OS_VERSION / 100;
    (void)Str_PutNbr_Int32u(ver, 2, DEF_NBR_BASE_DEC, ' ', DEF_NO, DEF_NO, &val_buf[0]);
    val_buf[2] = '.';

    ver = (OS_VERSION % 100) / 10;
    (void)Str_PutNbr_Int32u(ver, 2, DEF_NBR_BASE_DEC, '0', DEF_NO, DEF_YES, &val_buf[3]);
    val_buf[5] = '\0';
#endif

#elif (LIB_STR_CFG_FP_EN == DEF_ENABLED)
#if (OS_VERSION > 30000u)
    ver = (CPU_FP32)OS_VERSION / 10000;
    (void)Str_PutNbr_Int32u(ver, 2, ' ', DEF_NO, &val_buf[0]);

    ver = (CPU_FP32)OS_VERSION / 100;
    (void)Str_PutNbr_Int32u(ver, 0, 1, '\0', DEF_YES, &val_buf[6]);
#else
    ver = (CPU_FP32)OS_VERSION / 100;
    (void)Str_PutNbr_Int32u(ver, 2, 2, '\0', DEF_YES, &val_buf[0]);
#endif
#endif

} else if (Str_Cmp(p_tok, "OS_TIME") == 0) {
    os_time_tick = (OS_TICK)OSTimeGet((OS_ERR *)0);
}

#if (LIB_STR_CFG_FP_EN == DEF_ENABLED)
    os_time_sec = (CPU_FP32)os_time_tick / OS_CFG_TICK_RATE_HZ;
    (void)Str_PutNbr_Int32u(os_time_sec, 7, 3, '\0', DEF_YES, &val_buf[0]);
#else
    os_time_sec = (CPU_INT32U)os_time_tick / OS_CFG_TICK_RATE_HZ;
    (void)Str_PutNbr_Int32u(os_time_sec,
                           7,
                           DEF_NBR_BASE_DEC,
                           '\0',
                           DEF_NO,
                           DEF_YES,
                           &val_buf[0]);
    (void)Str_Cat((void *)&val_buf[0],
                  ".",
                  &val_buf[0]);

    os_time_len = Str_Len((void *)&val_buf[0]);
    os_time_ms = (CPU_INT32U)(os_time_tick % OS_CFG_TICK_RATE_HZ);
    os_time_ms *= 1000 / OS_CFG_TICK_RATE_HZ;
    (void)Str_PutNbr_Int32u(os_time_ms,
                            3,
                            DEF_NBR_BASE_DEC,
                            '0',
                            DEF_NO,
                            DEF_YES,
                            &val_buf[os_time_len]);
#endif

} else if (Str_Cmp(p_tok, "NET_VERSION") == 0) {    /* ------- NETWORK PROTOCOL SUITE VALUES ------- */    (5)
#if (LIB_VERSION < 126u)
#if (NET_VERSION > 25u)
    ver = (NET_VERSION / 10000u);
    (void)Str_PutNbr_Int32u(ver,
                            2,
                            DEF_NBR_BASE_DEC,
                            '0',
                            DEF_NO,
                            DEF_NO,
                            &val_buf[0]);
    val_buf[3] = ':';

    ver = (NET_VERSION / 100) % 100u;
    (void)Str_PutNbr_Int32u(ver,
                            2,
                            DEF_NBR_BASE_DEC,
                            '0',
                            DEF_NO,
                            DEF_NO,
                            &val_buf[3]);
    val_buf[5] = ':';
    ver = (NET_VERSION / 1) % 100u;
    (void)Str_PutNbr_Int32u(ver,
                            2,
                            DEF_NBR_BASE_DEC,
                            '0',
                            DEF_NO,
                            DEF_YES,
                            &val_buf[6]);
    val_buf[8] = '\0';
#else
    ver = NET_VERSION / 100;
    (void)Str_PutNbr_Int32u(ver,
                            2,
                            DEF_NBR_BASE_DEC,
                            '0',
                            DEF_NO,
                            DEF_NO,
                            &val_buf[0]);
    val_buf[2] = ':';
    ver = (NET_VERSION / 1) % 100u;
    (void)Str_PutNbr_Int32u(ver,
                            2,
                            DEF_NBR_BASE_DEC,
                            '0',
                            DEF_NO,
                            DEF_YES,
                            &val_buf[3]);
    val_buf[5] = '\0';
#endif

#elif (LIB_STR_CFG_FP_EN == DEF_ENABLED)
#if (NET_VERSION > 20u)
    ver = (CPU_FP32)NET_VERSION / 10000u;
    (void)Str_PutNbr_Int32u(ver,
                        2,
                        2,
                        '\0',
                        DEF_NO,
                        &val_buf[0]);

    ver = (CPU_FP32)NET_VERSION / 100;
    (void)Str_PutNbr_Int32u(ver,
                        0,
                        2,
                        '\0',
                        DEF_YES,
                        &val_buf[6]);
#else
    ver = (CPU_FP32)NET_VERSION / 100;
    (void)Str_PutNbr_Int32u(ver,
                        2,
                        2,
                        '\0',
                        DEF_YES,
                        &val_buf[0]);
#endif
#endif
```

