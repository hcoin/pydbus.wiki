The top level translation specification is a dictionary.  It can be passed directly within
the bus.get(...,translation_spec=myspec), or in a translation file for dbus path
my.dbus.path:

pydbus/translations/my_dbus_path.py

Which contains:

`'''Everything the user needs to be successful with this translation.'''`  

`my_dbus_path = { #translation spec for my.dbus.path`    
  `'key name of signal, property or method 1': { \<a dataflow spec\> },`  
  `'key name of signal, property or method 2': { \<another dataflow spec\> },`   
  `'key name of signal, property or method 3': { \<yet another dataflow spec\> },`   
`#...`  
`}`  



The argument to translation_spec MUST be a dictionary or 'None' or omitted
(same as 'None').  The keys of the dictionary are the names of the methods,
properties or signals for which translations are provided,

For each dbus path, we see too often the same name used as a key for method, property or
signal. So the top level dictionary value associated with each specific
dbus 'key' name has but one entry per key name, no matter how often it is re-used.

The next level of spec is the dataflow dictionary.
