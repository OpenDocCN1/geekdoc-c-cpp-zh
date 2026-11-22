Encapsulate the application's functional core inside a model whose implementation is independent of specific user interface look-and-feel and mechanics. For each aspect of the model to be presented in the application's user interface, introduce one or more self-contained views. Associate each view with a set of controllers that receive user input and translate this input into requests for either the model or the associated view. Let users interact with the application solely through the controllers.

Connect the model, view, and controller components via a change propagation mechanism: when the model changes its state, notify all views and controllers about this change so that they can update their state accordingly and immediately via the model's APIs.

♦♦♦♦

A MODEL-VIEW-CONTROLLER arrangement separates responsibilities of an application that tend to change at a different rate, to support their independent evolution.

The model defines the functional heart of the interactive application, thus its internal structure depends strongly on the application's specific domain responsibilities. Often the model is partitioned into one or more application DOMAIN OBJECTS (208), one for each self-contained responsibility. The implementation of the model should not rely on specific I/O data formats or view and controller APIs, to avoid having to change the model when the user interface changes.

Each coherent piece of information that is presented in the application's user interface is encapsulated within a self-contained view, together with functionality to retrieve the respective data from the model, transform this data into its output format, and display the output in the user interface. This self-containment allows views to evolve without affecting one another or the model. Two typical types of view are TEMPLATE VIEW (345) and TRANSFORM VIEW (347). A TEMPLATE VIEW renders model information into a predefined output format. A TRANSFORM VIEW creates its output by rendering each data element individually that it retrieves from the model.

Each view of the system is associated with one or more controllers to manipulate the model's state. A controller receives inputs through an associated input device such as a keyboard or a mouse, and translates it into requests to its associated view or the model. There