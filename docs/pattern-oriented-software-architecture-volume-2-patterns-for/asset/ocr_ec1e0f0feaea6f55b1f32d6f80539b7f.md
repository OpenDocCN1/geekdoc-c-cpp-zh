This proxy class is implemented using the Half-Object plus Protocol [PLoPD1] pattern, which defines an object interface that encapsulates the protocol between the proxy and a management agent. When an event of a particular Event_Type occurs, the management agent returns the corresponding completion event to the Management_Agent_Proxy. This proxy then invokes the method completion_event() on the Callback_Handler. This method returns a pointer to the Completion_Handler_ACT that the management application passed to subscribe() originally, as shown in implementation activity 6 (271).

The concrete ACT. Management applications playing the role of initiators and management agent services in our e-commerce system exchange pointers to Completion_Handler_ACT subclass objects, such as the following Management_Completion_Handler:

```
class Management_Completion_Handler :
public Completion_Handler_ACT {
private:
Window *window_; // Used to display and
Logger *logger_; // to log completion events.
public:
Management_Completion_Handler (Window *w, Logger *l):
window_ (w), logger_ (l) {}
virtual void handle_event
(const Completion_Event &event) {
window_->update (event);
logger_->update (event);
}
};
```

The parameters passed to the Management_Completion_Handler constructor identify the concrete completion handler state used by the management application to process completion events. These two parameters are cached in internal data members in the class, which point to the database logger and the GUI window that will be updated when completion events arrive from management agents via the handle_event() hook method. This hook method is dispatched by the Callback_Handler::completion_event() method, as shown in implementation activity 6 (271).

The main() function. The following main() function shows how a management application invokes asynchronous subscription operations on a management agent proxy and then processes the