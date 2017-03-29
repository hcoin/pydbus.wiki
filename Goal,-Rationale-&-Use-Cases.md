The original pydbus author wrote the aim best:  _Pydbus aims to make dbus 'fully pythonic'_.  That is:

> 'Fully Pythonic' -  A capability offered to python users that appears to be implemented as if it was written from the ground up as a python program.

Any 'Fully Pythonic' DBus package would include: 
* named arguments as well as positional in methods and signals, 
* passing standard python library class instances as such, that is: not forcing each user to write custom code to separate several attributes of a single instance to / from this or that argument position,
* creating a means for dbus service publishers / python porters to specify once then distribute to everyone everything necessary to convert standard pythonic standards and practices to/from dbus specific formats,
* default values for arguments,
* building in 'future proofing' to existing code: so only changes to the translation spec are necessary to allow code for future or older versions of either the python or dbus side to work with available python/dbus code,
* providing a means to add version information to methods/signals so python users can write more maintainable code,
* hiding dbus-specific machinery for all python users like:
    1. whether an integer is packed big or little end first, signed or not, number of bits,
    1. whether a floating point number is double or single precision, 
    1. whether a dbus server is expecting a single character string to be sent as a char or a byte or a string,
    1. managing the formatting of arguments to those dbus methods that accept argument formats that can vary from call to call (dbus 'variants' in python-to-dbus introspection strings),
    1. dbus services requiring integers not to keep track of amounts but to represent a state or condition instead of the name for it (e.g. 1 instead of 'red', 2 instead of 'blue'.)
    1. dbus services using individual bits in one integer as a collection of related boolean 'flags' (e.g. & 1 fan on, & 2 heat on, & 4 light on, &7==0 all off)
    1. dbus services that use a few bits here and there in a larger integer as little integers representing list indexes, while using other bits as boolean flags, and others as mini-integers. ( e.g.: 0x1 fan up, 0x2 fan middle, 0x3 fan down, 0x4 light on, bits 0x8,0x16,0x32 as vent angle 0 to 7)  These formats are common in hardware device registers.

    



Pydbus, with no translation specification in effect, is already 'fully pythonic' for a particular subset of dbus capabilties.  The subset is:


As pydbus now offers dbus service publishers the ability to write a one-time, dbus path specific pydbus translation dictionary available to all: only users who care to look will be able to tell whether methods, properties or signals were satisfied by ordinary local python code, or provided via dbus facilities.


