
### 10.3.9. Performance measures

Some standard performance measures are computed automatically while the protocol program is running. SMURPH offers tools for creating non-standard statistics. Objects of type RVARIABLE can be created by the user and processed by a collection of standard methods implementing typical operations on random variables, e.g., adding a new sample, combining two random variables into one, and exposing (i.e., printing out or displaying) the parameters of a random variable.

### 10.3.10. Observers

Besides conventional tools for program debugging, such as local assertions and protocol tracing functions, SMURPH offers means for verifying compound dynamic conditions that can be viewed as an alternative specification of the modeled protocol.

Observers are process-like objects that can be used for expressing global assertions involving the combined behavior of more than one regular process. They are somewhat reminiscent of the tools with the same name described by Groz.16

A regular process specifies its waking conditions (by calling wait) in terms of events triggered by A/s. An observer specifies its waking conditions by invoking a sequence of inspect requests identifying classes of waking scenarios for regular protocol processes. By calling inspect (s, p, ps, os), the observer indicates that it wants to be restarted in state os when a process of type p owned by station a is awakened in state ps. The symbol ANY used in place of any of the first three arguments is a wildcard—it stands for an arbitrary value. In such a case, the observer is restarted by any event that matches the other parameters of inspect.

Configurations of inspect requests describe the observer's transition function, which can be viewed as a description of state transitions in the entire collection of protocol processes. As regular assertions verify some Boolean properties of a program, observers verify state transitions in a distributed system and make sure that these transitions conform to a set of specifications. In this sense, observers are conformance testing tools.

## 10.4. ATM SWITCH MODEL IN SMURPH

To demonstrate how our package can be used to model realistic networking solutions, we will discuss a SMURPH prototype of an ATM switch. The limited size of this chapter makes it impossible to discuss the full implementation of a realistic ATM switch; however, we can have a look at a generic model of the common part of all ATM switches. Real ATM switches may exist in different flavors, depending on the organization of their switching fabric, buffer space, and call admission and traffic policing schemes (e.g., see Rooijolamini, Cherkassky, and Garver"). In our generic model, we encapsulate the common properties of all ATM switches into one base type that can be used to derive specific switch models.

### 10.4.1. Generic switch architecture

The base ATM switch type can be defined as follows:

```
station Switch {
    Port **IPorts, **OPorts; int NPorts;
    Mailbox **Ready;
    virtual int vciSwitch (Cell*, int) { };
    virtual void callCell (Cell*, int) { };
    virtual void dataCell (Cell*, int) { };
    virtual CBuf *outCell (int) { return NULL; };
    void setup (int np) {
        NPorts = np; IPorts = new Port* [np];
        OPorts = new Port* [np]; Ready = new Mailbox* [np];
        for (i = 0; i < np; i++) Ready [i] = create Mailbox;
    };
};
```

An ATM switch must be equipped with a number of input ports and the same number of output ports (ATM links are bidirectional). These elements are represented by the arrays of port pointers (IPorts and OPorts). Note that the arrays are created by the switch setup method, but the ports themselves are not. To this end will be taken care of by a separate "geometry" module that will configure the switch into a network. The number of port pairs is specified when the switch is created (the argument of setup) and stored in NPorts.

At this level of description, the functionality of our switch is described by four virtual methods acting as placeholders for the switch's functional modules that will have to be provided for each specific switch type. Method callCell is called upon the arrival of a signaling cell; its role is to carry out the connection setup protocol. The first argument points to the cell itself and the second gives the index of the input port on which the cell has arrived. Method dataCell is used to deposit outgoing cells in the switch's buffer storage. The first argument identifies the cell to be deposited and the second gives the index of the output port on which the cell should be retransmitted. Another virtual method, outCell, removes from the switch's cell storage buffer containing the next cell to be transmitted on the output port specified by the argument. The role of the mailboxes (array Ready) is to indicate the availability of outgoing cells (per output port) by triggering events when such cells become available.

VCI switching is implemented by method vciSwitch, which takes an incoming cell together with the index of the port of its arrival and produces the index of the output port on which the cell should be retransmitted. As a side effect, the function also replaces the VCI number in the cell header with a new value.

Although our switch is far from being fully specified, its object-oriented organization makes it possible to program the generic part of its behavior without having to worry about implementation details. Below we list the complete specification of the input process responsible for accepting cells arriving at the switch. A separate instance of this process is run for every input port.

```
#define TheCell ((Cell*) ThePacket)

process Input (Switch) {
    Port *Iport; int PIndx;
    void setup (int pn) { IPort = S->IPorts [PIndx = pn] ; };
    states (WaitCell, Enter);
    perform {
        int op;
        state WaitCell:
        IPort->wait (BOT, Enter);
        state Enter:
        if (TheCell->Type != DATA)
            S->callCell (TheCell, PIndx);
        else
            if ((op = S->vciSwitch (TheCell, PIndx)) != NONE)
                S->dataCell (TheCell, op);
            skipto WaitCell;
    };
};
```

When the process is created, its setup method assigns the index of the input port to be serviced by the process to its local attribute PIndx and the pointer to the actual port to IPort (S is a standard attribute pointing to the station at which the process is running). The execution starts in the first state (WaitCell) in which the process waits for a cell arrival on the input port (event BOT). When this happens, the process transits to state Enter, where it examines the cell type.

The cell whose arrival has triggered the standard BOT (beginning of transmission) event is available to the process via TheCell, which is an alias for the standard pointer ThePacket belonging to the process environment. For any event caused by a packet, this pointer is automatically set to point to the packet responsible for the event.

If the cell is not a data cell (i.e., it is a signaling cell), the process calls the callCell method of the switch. Otherwise, based on the VCI attribute of the cell, the cell is entered to the buffer storage (by dataCell) and tagged with the index of the output port. Data cells with incorrect VCIs (indicated by value NONE returned by vciSwitch) are ignored. Having completed the processing of one incoming cell, the process moves back to state WaitCell (operation skipto) to await another cell arrival.

The output end of the switch is serviced by a collection of output processes, one output process associated with one output port.

```
process Output (Switch) {
Port *OPort; int PIndx; CBuf *SBuf; Mailbox *Ready;
void setup (int pn) {
OPort = S->OPorts [PIndx = pn]; Ready = S->Ready [pn];
}
states {Acquire, XDone};
perform {
state Acquire:
if ((SBuf = S->outCell (PIndx) == NULL)
Ready->wait (NEWITEM, Acquire);
else
OPort->transmit (SBuf->cell (), XDone);
state XDone:
OPort->stop (); SBuf->free ();
proceed Acquire;
};
}
```

The process starts in state Acquire, where it calls outCell trying to get a ready cell directed to the output port. If this operation fails, the process awaits a mailbox event indicating the availability of an outgoing cell and then tries again. Note that outCell returns a pointer to the cell buffer. To get hold of the cell, the process executes the cell method of the buffer (see the next section). The cell is transmitted on the output port (operation transmit) and, when this operation is complete, the process transits to state XDone. In that state, the process
