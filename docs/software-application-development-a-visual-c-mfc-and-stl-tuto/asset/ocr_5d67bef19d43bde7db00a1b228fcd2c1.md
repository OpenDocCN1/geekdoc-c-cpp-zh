![](bbox=[0.28, 0.08, 0.65, 0.3])

FIGURE 15.2 Divide block, of width, w, and height, h, showing two ports, P1 and P1,i, where port P1 is located using a port position angle theta_i = -pi alpha.

```
double b;    // dist from middle of block (local y=0) to port
             // (up is > 0, down is < 0)
double height;    // height of block
double pi = PI;   // pi rounded.
double alpha;     // angle in radians
double theta;     // angle in radians
double width;     // width of block
CString sMsg;     // string to be displayed
UINT nType = MB_OK;  // style of msg. box
UINT nIDhelp = 0;   // help context ID for the msg.
vector<CPort*> :: iterator it_port; // iterator for vector
             // of CPort ptrs.

// Init paras
height = GetBlockShape().GetBlockHeight();
width = GetBlockShape().GetBlockWidth();
dist = height/(n_inputs + 1);

// Simple msg.
// sMsg.Format("\n CDivideBlock::CalculatePortPositionAngles(),
// height = %lf, dist = %lf\n", height, width, dist);
// AfxMessageBox(sMsg, nType, nIDhelp);

// Get vec of input ports
vector<CPort*> &vec_input_ports = GetVectorOfInputPorts();
// vector of input ports

// Loop through the vector and set the port position angle
for(it_port = vec_input_ports.begin(); it_port != vec_input_ports.
    end(); it_port++)
{
    b = height/2 - (i+1)*dist;  // b = top of block - a multiple of
                                // dist
    alpha = atan(2.0*b/width);  // tan(theta) = b/(w/2) = opp./adj.
    theta = pi - alpha;         // theta w.r.t. block coord. sys.
    theta = theta*180.0/pi;     // convert from radians into degrees
    (*it_port)->SetPortPositionAngle(theta); // set the port
    position angle
    (*it_port)->CalculatePortPosition(); // calculate port posn based
    on prev. angle.
}
```