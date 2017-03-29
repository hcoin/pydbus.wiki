The original pydbus author wrote a  best:  _Pydbus aims to make dbus 'fully pythonic'_.  That is:

> 'Fully Pythonic' -  A capability offered to python users that appears to be implemented as if it was written from the ground up as a python program.

Examples include: 
* named arguments as well as positional in methods and signals, 
* use of standard python library class instances that otherwise might take several arguments to communicate, 
* default values for arguments,

Pydbus, with no translation specification in effect, is already 'fully pythonic' for a particular subset of dbus capabilties.  The subset is:


As pydbus now offers dbus service publishers the ability to write a one-time, dbus path specific pydbus translation dictionary available to all: only users who care to look will be able to tell whether methods, properties or signals were satisfied by ordinary local python code, or provided via dbus facilities.


