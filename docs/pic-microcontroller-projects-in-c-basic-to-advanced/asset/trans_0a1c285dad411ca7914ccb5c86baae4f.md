

PWM操作。以下程序代码展示了如何加载PWM寄存器对：

```
CCPR1L = N >> 2;
Temp = N & 0x03;
Temp = Temp << 4;
CCP1CON = Temp | 0x0C;
```

在本项目中，使用了前一项目中描述的自制光学编码器（带有八个孔）。编码器数据每10 ms读取一次。如果n是0.01秒内通过探测器前方的孔数，那么1秒内有100n个孔通过。如果N是编码器上的孔数，电机转速由以下公式给出：

Motor speed = 100n/N 转/秒

当N = 8时，

Motor speed = 100n/8 = 12.5 转/秒

或

电机转速（转/分）= 750n

定时器中断TMR0设置为每10 ms产生一次中断，电机转速在中断服务例程中计算。

假设预分频值为128，时钟为8 MHz（T = 0.125 µs），10 ms中断的TMR0寄存器值可由以下公式得出：

TMR0L = 256 - 10000/(4 x 0.125 x 128) = 100.

## 项目硬件

项目电路图如图7.183所示。电机转速通过光学编码器反馈至微控制器的RA0输入。微控制器的PWM输出通过MOSFET晶体管驱动电机。一个LCD连接到PORTB，用以显示实际电机转速（转/分）。

![](img/1211a917271e756b4192a7e17be95088_627_0.png)

图7.183：项目电路图。

## 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC程序清单如图7.184所示（MIKROC-MTRONOFF.C）。在主程序开始时，配置I/O端口并初始化LCD。然后，配置PWM模块以产生周期为9.1 ms的脉冲。定时器2用于为PWM模块提供时钟，定时器0配置为每10 ms产生一次中断。所需转速设置为2000 RPM，死区为100，即要求保持转速在2000 ± 100 RPM之间。主程序的其余部分计数编码器脉冲。

在中断服务例程中，重新加载定时器寄存器TMR0L，计算电机转速，并使用以下程序代码应用开/关控制动作：

```
/* IF SLOW */
if(RPM < (DesiredRPM - Deadband))
{
    SetSpeed(200); // Rotate motor FAST
}
/* IF FAST */
if(RPM > (DesiredRPM + Deadband))
{
    SetSpeed(2); // Rotate motor SLOW
}
```

## 闭环开/关电机转速控制

在本项目中，使用反馈和简单的开/关型控制来控制直流电机。电机转速使用自制光学编码器进行测量。

如果电机转速高于所需转速，则切断电机供电；反之，如果电机转速低于所需转速，则向电机施加全功率。

电机通过VN66AFD型MOSFET晶体管连接到微控制器。微控制器的PWM模块用于向电机提供控制脉冲。一个LCD连接到PORTB，LCD每秒显示一次实际电机转速。

光学编码器连接到微控制器的RA0输入。电机由CCP1 (RC2)输出驱动。

使用自制光学编码器。编码器有8个孔，并连接到直流电机轴上。使用红外光源和探测器，并连接到微控制器以计数通过探测器前方的孔数。然后以RPM计算转速并在LCD上显示。

作者：Dogan Ibrahim
日期：2013年10月
文件：MIKROC-MTRONOFF.C

```
LCD module connections:
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

#define ENCODER PORTA.RA0
unsigned int Cnt = 0;
unsigned int RPM, DesiredRPM, DeadBand;
unsigned char Txt[7] = "RPM=   ";
unsigned char DsplyCnt = 0;

//
// This function sets the motor speed
//
```

图7.184：mikroC Pro for PIC程序。

```
void SetSpeed (unsigned char N)
{
    unsigned char Temp;

    CCPR1L = N >> 2;
    Temp = N & 0x03;
    Temp = Temp << 4;
    CCP1CON = Temp | 0x0C;
}
```

// 这是定时器0中断服务例程。程序每10 ms跳转到这里。
// 实际电机转速与所需转速进行比较，电机要么
// 以全电压（最大转速）运行，要么以低电压（最小转速）运行。电机
// 转速在LCD上显示。

```
void interrupt(void)
{
    TMR0L = 100;        // Reload Timer register
    RPM = 750*Cnt;      // Actual motor speed (in RPM)
    Cnt = 0;

    /* IF SLOW */
    if(RPM < (DesiredRPM - Deadband))
    {
        SetSpeed(200);    // Rotate motor FAST
    }

    /* IF FAST */
    if(RPM > (DesiredRPM + Deadband))
    {
        SetSpeed(2);      // Rotate motor SLOW
    }

    DsplyCnt++;
    if(DsplyCnt == 100)    // 1 second (10msx100=1s) ?
    {
        DsplyCnt = 0;
        Lcd_Cmd(_LCD_CLEAR);   // Clear LCD
        Lcd_Out(1,1,"RPM=");   // Convert into string
        Ltrim(Txt+4);          // Remove leading spaces
        Lcd_Out(1,1,Txt);      // Display speed every second
    }

    INTCON.T0IF = 0;    // Re-enable TMR0 interrupts
}
```

// 所需RPM设置为2000，DeadBand设置为100 RPM

```
void main()
{
    ANSELA = 0;        // Configure PORTA as digital
    ANSELB = 0;
    ANSELC = 0;
    TRISA = 1;
    TRISB = 0;
    // Configure PORTB as digital
    // Configure PORTC as digital
    // Configure RA0 as input
    // Configure RB0 as input
    LCD_Init();
    // Initialize LCD
    // Configure the PWM module
    //
    // Set Timer 2 ON and prescaler to 4
    T2CON = 0x05;
    // Load Timer 2 PR2 register with 49
    PR2 = 0x31;
    // Motor Off to start with
    CCPR1L = 0;
    // Configure CCP1 (RC2) as output
    TRISC = 0;
    // Enable PWM module
    CCP1CON = 0x0C;
    // Use Timer 2 for the PWM module (CCP1)
    CCPTMRS0 = 0;
    // Configure TMR0 in 8 bit mode to generate interrupts every 10ms
    //
    // 8-bit mode, prescaler = 128
    T0CON = 0xC6;
    TMR0L = 100;
    // Timer value for 10ms timer overflow
    INTCON = 0xA0;
    // Enable TMR0 interrupts

    DesiredRPM = 2000;
    DeadBand = 100;
    // Desired RPM
    // Deadband range

    while(1)
    {
        while(ENCODER == 0);
        Cnt++;
        while(ENCODER == 1);
    }
}
```

图7.184（续）

函数SetSpeed相应地加载PWM模块的CCPR1L和CCP1CON寄存器。LCD每秒显示一次实际电机转速。

## 索引

注：带有“f”的页码表示图表；“t”表示表格。

### A

- A39675LB双极步进电机，609
- Ab函数，47
- 以太网访问方法，510–513
  - 电子邮件，512
  - 使用自定义应用程序，512
  - 使用HyperTerminal，511
  - 在PC上使用Web浏览器，511，511f
- Acos函数，48
- 动作命令，339
- 有源RFID标签，370
- ADC_Get_Sample函数，504，535
- ADC_Init函数，503–504
- Adc_Read()函数，131–136，144–146
- 实时闹钟，436–439，436f–438f，440f
- GLCD高度表显示，490–501，491f，493f，495f–496f，501f
- 任意波形生成，229–232，232f–233f，235f
- 数组，12–14
  - 字符，12–13
- Asin函数，48
- 汇编语言指令，45
- 汇编程序，2
- Atan函数，48
- Atan2函数，48
- 自动项目参见CAN总线；本地互连网络（LIN）总线

### B

- GLCD气压计显示，490–501，491f，493f，495f–496f，501f
- 波特率，290，303–304
- BEGIN-END，52，52f
- CAN总线有偏分割终止，552–553
- 双极A/D转换器，216
- 双极步进电机，600
  - 驱动，608–611，609f–612f，614f
  - 驱动序列，601f
  - 绕组，600f
- CAN总线中的比特填充，556
- 蓝牙，5f
  - 主机模式中的串行通信，361–369，362f，364f，368f
  - 程序测试，368–369
  - 从机模式中的串行通信，333–361，335f–336f，338f，338f–339f，343f–348f，353f–354f，356f
    - 建立连接，342
    - 手动连接，342–346
    - 修改，355
    - 编程，352–355
    - 项目测试，355
  - RN4X蓝牙，334–335，334f
- BusyUSART函数，199
- 蜂鸣器，156

### C

- C，<address>命令，341
- 带键盘和液晶显示器的计算器，190–201，190f–194f，202f
  - 使用内置键盘功能的程序，197f，198–201，199f
  - 基于PC的，304–306，305f，307f，310f
- CAN总线，535–536，550–577，551f
  - 比特填充，556
  - 配置模式，561
  - 数据帧，553–555
  - 禁用模式，561
  - 错误帧，555
  - 错误识别模式，562
  - 仅监听模式，561
  - 环回模式，561
  - 消息接收，562–563
  - 消息发送，562
  - 名义比特时序，556–558
  - 正常操作模式，561
  - 过载帧，555–556
  - PIC微控制器接口，558–559，558f–559f
  - PIC18F258微控制器，559–561
  - 远程帧，555
  - 温度传感器和显示项目，568–569，569f–570f，577f
    - COLLECTOR处理器，569
    - COLLECTOR程序，574–577，575f
    - DISPLAY处理器，569–570
    - DISPLAY程序，570–574，571f
  - 终止方法，553f

