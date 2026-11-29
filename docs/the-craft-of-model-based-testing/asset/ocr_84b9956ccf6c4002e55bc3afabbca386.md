```
{
    private STATE state;
    public enum STATE
    {
        DOOR_UP,            //Door is currently up
        DOOR_DOWN,          //Door is currently down
        DOOR_STOPPED_DOWN,  //Door stopped while moving down
        DOOR_STOPPED_UP,    //Door stopped while moving up
        DOOR_CLOSING,       //Door currently closing
        DOOR_OPENING        //Door currently opening
    }

    private MOTOR_STATE motor_state;
    public enum MOTOR_STATE
    {
        MOTOR_UP,           //Motor going up
        MOTOR_DOWN,         //Motor going down
        MOTOR_STOPPED       //Motor stopped
    }

    public Object getState() {
        return state;
    }

    public GarageDoorOpener()
    {
        reset(true);
    }

    public void reset(boolean testing) {
        state = STATE.DOOR_DOWN;
        motor_state = MOTOR_STATE.MOTOR_STOPPED;
    }

    @Action public void Control_Signal()
    {
        if(state == STATE.DOOR_UP)
        {
            state = STATE.DOOR_CLOSING;
            motor_state = MOTOR_STATE.MOTOR_DOWN;
            return;
        }
    }
```