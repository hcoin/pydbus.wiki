The original pydbus author, Linus Lewandowski, wrote this package's aim as a sentiment:  _Pydbus aims to make [D-Bus](https://www.freedesktop.org/wiki/Software/dbus/) ['fully pythonic'](https://www.python.org/dev/peps/pep-0020)_.  

Such a package for the D-Bus system, (which passes structured messages including the message's format between  entirely independent processes to provide well described services), would include the ability to: 

* name arguments in methods and signals as well as 'C style' position sensitive argument lists, 
* exchange typical standard library and other class instances as such, that is: not forcing each user to write custom code to pick out and reformat attributes into the data format, argument position order the messaging system understands. i.e:

      xx.assess_and_update(<instance of a standard class>)

      not

      yy = xx.assess_and_update(helper(instance.this),instance.that.byteswap(),str(instance.whatnot))   
      instance.this = str(yy[0])  
      instance.that = yy[1].byteswap()  
      instance.whatnot = int(yy[2])  
`
* create a means for dbus service publishers / python porters to specify once then distribute to everyone everything necessary to bring D-Bus published services to 'pythonic' standards,
* offer default values for missing named arguments,
* build in 'future proofing' to existing code: so only changes to the translation spec are necessary to allow code for future or older versions of either the python or dbus side to work with available python/dbus code,
* provide a means to add version information to methods/signals so python users can write more maintainable code,
* remove the need for python users to manage distracting, non-pythonic, dbus-specific machinery like:
    1. whether an integer is packed big or little end first, signed or not, number of bits,
    1. whether a floating point number is double or single precision, 
    1. whether a dbus server is expecting a single character string to be sent as a char or a byte or a string,
    1. managing the formatting of arguments to those dbus methods that allow argument variability from call to call (dbus 'variants' in python-to-dbus introspection strings),
    1. dbus services using integers not to keep track of amounts but to represent a state or condition instead of the name for it (e.g. 1 instead of 'red', 2 instead of 'blue'.)
    1. dbus services using individual bits in one integer as a collection of related boolean 'flags' (e.g. & 1 fan on, & 2 heat on, & 4 light on, &7==0 all off)
    1. dbus services that use a few bits here and there in a larger integer as little integers representing list indexes, while using other bits as boolean flags, and others as mini-integers. ( e.g.: 0x1 fan up, 0x2 fan middle, 0x3 fan down, 0x4 light on, bits 0x8,0x10,0x20 as vent angle 0 to 7)  These formats are common in hardware device registers.


While this version of pydbus does do those things, earlier versions did not.  The original package gave a hint it was possible: to do all the 'plumbing' necessary to make remote service provided processing seem no different than using a typical python package. The original package did connect python attributes and methods to dbus properties and methods/signals, and hid the details of control and data flow on to, and off of the dbus.  The original package pretty much stopped at the boundaries of D-Bus capabilities common to all server specifications, including D-Bus design gaps which forced 'low level' very 'un-pythonic' D-Bus byte-fiddling into higher level code (e.g. calling methods that expect variant formatted arguments).

***

If your need is met by the roster below, you need understand only the base pydbus documentation to proceed:

* Dbus services expressed as properties that accept/return a format fixed not at call time but when programming.
* Signals and methods that use only positional arguments.
* Only make calls to dbus methods or publish signals that do not permit variant arguments (arguments whose format is specified at call time)
* Do not use tuples or lists with strings describing a state or condition but instead integers causing the user to maintain information about what each 'means'.
* Do not use separately named attributes for related boolean flags, smaller integers, but instead expect the user to manage the correct bits within a larger integer.
* Do not use classes that represent within one instance more than one argument to or from a dbus server.
* Uses only arguments that can be expressed as basic python tuples, dicts, lists, string, ints, booleans and doubles.
* Accept writing 'one of' code necessary to convert a collection of dbus-formatted arguments to/from python classes.


***

In order to enable 'fully pythonic' capabilities:

1. Enable the 'pythonic translation' at runtime when specifying the dbus path of interest.
1. Use a standard translation for the dbus path already published in the pydbus translation sub-directory, or use a translation spec provided by the user when setting up access to the dbus path.  (Feel free to submit translation specs for widely published dbus services for inclusion!)

By now it is plain the key to this capability for each dbus server is the python translation guidance used by pydbus. Summarizing this: The translation spec aims to provide enough expressive power no add-on functions need be provided in most cases to describe how to deliver a fully pythonic dbus interface. When the dbus information is too complex, the spec provides means to pass to user functions some or all python arguments to dbus (or dbus arguments to python) to yield desired results.

## The three levels of pydbus users

1. Most users: Those who want to make use of already finished capability, should first read through the translation specification (in the pydbus translations sub folder in a file with the dbus path as the name), which should be documented enough and readable enough to comprehend the entire python interface to the desired dbus path.  It may be the translation specification is very minimally documented, noting only those details different than the base package. Such partial specifications should give guidance as to how to understand typical dbus server specifications from a pydbus standpoint.  From there, read "Basic PyDBus Usage" and that should be enough to succeed.

1. Translation spec writers: If there is no translation specification available for the dbus path of interest, kindly read through the documentation in this wiki, starting with "Basic PyDBus Usage", moving on to "Introduction to Translation Specifications".  Scan the example specifications in the translation sub-folder.  Your spec can be tested by passing it directly to the routines at bus access setup time, or put in the translations folder under the dbus path name (with _ instead of .).  Translation spec writers would find little benefit from reading the source code.

1. Maintainers: The pydbus source code operates so 'down in the engine room' there is little in it of interest to anyone but maintainers.  I think most readers would find understanding it would generate deep insight into python's more unique capabilities.

By Harry G. Coin,
Copyright Quiet Fountain LLC,
March, 2017.
Document License Terms: GPL 