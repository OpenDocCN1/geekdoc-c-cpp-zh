```
public :

void input_time(int hh,int mm, int ss)
{
    hours=hh;
    minutes=mm;
    secs=ss;
}

time sum_time(time,time);

void show_time(char*s)
{
    cout << s << endl;
    cout << "Hours := " << hours << "\t" << "Minutes := " << minutes
    << "\t" << "Seconds := " << secs << endl;
}
};

time time :: sum_time(time A, time B)
{
    int h,m,s;
    time temp;
    s = A.secs + B.secs;
    m = A.minutes + B.minutes + s/60;
    h = A.hours + B.hours + m/60;
    temp.secs = s%60;
    temp.minutes = m%60;
    temp.hours = h;
    return temp;
}

void main( )
{
    clrscr( );
    time time1, time2, time3;
    time1.input_time(3,35,45);
    time2.input_time(4,56,45);
```