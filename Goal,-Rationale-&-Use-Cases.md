The original pydbus author wrote a  best:  _Pydbus aims to make dbus 'fully pythonic'_.  That is:

> 'Fully Pythonic' -  A capability offered to python users that appears to be implemented as if it was written from the ground up as a python program.

Any 'Pythonic' package would include: 
* named arguments as well as positional in methods and signals, 
* passing standard python library class instances as such, not forcing users to separate attributes to / from multiple argument positions,
* default values for arguments,
* managing dbus machinery like:
* * whether an integer is packed big or little end first, signed or not, number of bits,
* * whether a floating point number is double or single precision, 
* * whether a dbus server is expecting a single character string to be sent as a char or a byte or a string,
* * managing calls to services accepting formats that vary per use,
* Creating a means for dbus service publishers also to specify and distribute details necessary for a standard pythonic


Pydbus, with no translation specification in effect, is already 'fully pythonic' for a particular subset of dbus capabilties.  The subset is:


As pydbus now offers dbus service publishers the ability to write a one-time, dbus path specific pydbus translation dictionary available to all: only users who care to look will be able to tell whether methods, properties or signals were satisfied by ordinary local python code, or provided via dbus facilities.


