`translation_spec = {  'keyname' : \<dataflow spec\> ,...}`

### The DataFlow Specification

This level resolves two general conflict areas.  The first is the possible
use of one key name for any combination of signal, property or method.

The second is the possibly different translation needs of arguments flowing
from python code to the dbus such as when a service client calls a method or 
sets a property, from the translation needs of arguments flowing back from
the dbus to the caller.  In this case return arguments to the function call,
the value of a property being read, or the arguments to a user provided
signal function.  Of course when publishing a service, the data flow is reversed.



The allowed key : value pairs in the dataflow level dictionary are:

`{ 'method_py_to_dbus': to_dbus_dict_described_below,`  
  `#used when calling a method or publishing a reply`  

  `'method_dbus_to_py': from_dbus_dict_described_below,`  
  `#used to process method return values or accept published method arguments`  

  `'signal_dbus_to_py': from_dbus_dict_described_below,`  
  `#used to accept information when receiving a signal`  

  `'signal_py_to_dbus': to_dbus_dict_described_below,  `  
  `#used when sending a published signal`  
  
  `'property': property_dbus_dict_describied_below`  
  `#used both for setting and reading a property`  

  `'property_dbus_to_py': from_dbus_property_dict_described_below`  
  `'property_py_to_dbus': to_dbus_property_dict_described_below`  
   `#used in rare cases when a property needs a different set and get translation`  
  `}`  

Note: In the rare case there is a need for a different spec for when
getting and another for setting a property, the keys: property_dbus_to_py
and property_py_to_dbus can be specified, and if so, they override any
value set in property.

It is often the case that a dbus service does not offer properties and signals and methods.
There need only be entries for offered services.

Also, it is possible that the data flow in any particular direction for a
signal, property or method is non-existent, or requires no translation. For example,
a string, or a signed integer.  When there is no translation service needed for
an entire direction for a signal, key or method, leave out the related name, or
include it with a value of None.

Any other key/value pairs are ignored, but may be used in the future.

