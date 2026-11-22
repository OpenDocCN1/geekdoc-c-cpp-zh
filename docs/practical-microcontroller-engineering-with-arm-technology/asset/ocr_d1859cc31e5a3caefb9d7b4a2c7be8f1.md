```
void initCAN(void)
{
    SYSCTL->RCGC2 = 0x22;             // enable & clock PB & PF
    SYSCTL->RCGC0 = 0x10000000;       // enable & clock CAN0 module
    GPIOF->DEN = 0x40;                // PF1 ~ PF3 as digital pins
    GPIOF->DIR = 0x40;                // PF1 ~ PF3 as output pins
    GPIOF->PCTL = 0x00000000;         // set PF1 ~ PF3 as GPIO function pins
    GPIOB->PCTL = 0x88000000;         // set PB4 & PB5 as CAN0 pins
    GPIOB->DEN = 0x3F;                // PB 5 ~ PB0 as digital pins
    GPIOB->DIR = 0x2F;                // PB5, PB3 ~ PB0 output pins, PB4 input pin
    CANInit(CAN0_BASE);               // tseg2 = 1, tseg1 = 5, sjw = 4 = 1, BRP = 6 - 1
    CANBitRateSet(CAN0_BASE, CANIntHandler); // register interrupt handler
    CANIntRegister(CAN0_BASE, CANIntHandler);
    CANIntEnable(CAN0_BASE, CAN_INT_MASTER|CAN_INT_ERROR|CAN_INT_STATUS);
    CANIntEnable(CAN0);
    IntMasterEnable();
    CANEnable(CAN0_BASE);
}

void SendMsgObj(uint8_t *tdata, ICANMsgObject *sMsg, uint8_t *rdata, ICANMsgObject *rMsg)
{
    tMsgObj ui32MsgId = 1;
    tMsgObj ui32MsgLen = 0;
    tMsgObj ui32MsgFlag = MSG_OBJ_TX_INT_ENABLE;
    tMsgObj ui32MsgLen = sizeof(data);
    tMsgObj ui32MsgData = sdata;
    rMsg->ui32MsgID = 0;              // CAN msg ID = 0 for any message object
    rMsg->ui32MsgIDMask = 0;          // mask is 0 for any ID
    rMsg->ui32MsgFlags = MSG_OBJ_ID_FILTER;
    rMsg->ui32MsgLen = sizeof(rdata);
    rMsg->ui32MsgData = rdata;
    CANMessageSet(CAN0_BASE, 2, rMsg, MSG_OBJ_TYPE_RX);
}

void TransMsg(uint8_t *tData, ICANMsgObject *sMsg)
{
    int index;
    for (index = 0; index < 4; index++)
        sData[index] = ui8MsgData[index];
    CANMessageSet(CAN0_BASE, 1, sMsg, MSG_OBJ_TYPE_TX);
    sMsg->ui32MsgLen();
    sMsg->ui32MsgData = tData;
    if(GPIOP->DATA = 0x0; // set both red & blue LEDs on to indicate this error
    }
}

void RecvMsg(uint8_t *rData, ICANMsgObject *rMsg)
{
    while(1)
    {
        if(rFlag == 1)
        {
            rMsg->ui32MsgData = rData;
            CANMessageGet(CAN0_BASE, 2, rMsg, 0);
            rFlag = 0;
            if(rMsg->ui32Flags & MSG_OBJ_DATA_LOST)
            GPIOP->DATA = 0x2; // set red LED on to indicate this data lost
            break;
        }
    }
}
```

Figure 10.20. The detailed codes for the second through the fifth parts.