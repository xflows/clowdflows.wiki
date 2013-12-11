# Widget and Abstract Widget #

There is a distinction between a Widget and an Abstract Widget In the workflows app of the Mothra project.

Widgets are actual instances of widgets that belong to a specific workflow and were created by a **user** of ClowdFlows. An abstract widget is an object that is created by a ClowdFlows **developer** (or a **user** in case of importing a Web Service). Abstract widgets do not belong to specific workflows, but in categories.

When a user puts a widget on the canvas happens is this: a new widget is created where all the information about the widget is copied from an abstract widget. Inputs are created by copying abstract inputs (the same with outputs). Almost every widget has a corresponding Abstract Widget that it is derived from (the exceptions are the process control widgets - the subprocess, input, output, for input, and for output).

When developing your own widgets, you will create Abstract Widgets.