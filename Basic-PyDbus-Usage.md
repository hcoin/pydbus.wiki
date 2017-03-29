 The project begins with reading through the pydbus translation specification in the file whose name is the D-Bus service in the PyDBus translations sub folder.  This will either be documented and readable enough to be complete for that service, or it may be very minimally documented, noting only those details needed to understand the typical D-Bus server specifications from a PyDBus standpoint.  From there, read "Basic PyDBus Usage" and that should be enough to succeed.
If your need is met by the roster below, you need understand only the base PyDBus documentation to proceed:In order to enable 'fully pythonic' capabilities:

1. Enable the 'pythonic translation' at runtime when specifying the D-Bus path of interest.
1. Use a standard translation for the D-Bus path already published in the PyDBus translation sub-directory, or use a translation spec provided by the user when setting up access to the D-Bus path.  (Feel free to submit translation specs for widely published D-Bus services for inclusion!)

* D-Bus services expressed as properties that accept/return a format fixed not at call time but when programming.
* Signals and methods that use only positional arguments.
* Only make calls to D-Bus methods or publish signals that do not permit variant arguments (arguments whose format is specified at call time)
* Do not use tuples or lists with strings describing a state or condition but instead integers causing the user to maintain information about what each 'means'.
* Do not use separately named attributes for related boolean flags, smaller integers, but instead expect the user to manage the correct bits within a larger integer.
* Do not use classes that represent within one instance more than one argument to or from a D-Bus server.
* Uses only arguments that can be expressed as basic python tuples, dicts, lists, string, ints, booleans and doubles.
* Accept writing 'one of' code necessary to convert a collection of D-Bus-formatted arguments to/from python classes.


 ` from pydbus.bus import SystemBus`
  `bus=SystemBus()  # or SessionBus() `
  `xx=bus.get(...usual arguments...,translation_spec=True)`
  `#any use of xx will need only python standard classes and variables.`
  
If you want to understand how the translation treats the particular
service you want to use, read the file whose name is the dbus path
(e.g. 'org.freedesktop.ServiceIWant') in the 'translations' directory
beneath this pydbus code.