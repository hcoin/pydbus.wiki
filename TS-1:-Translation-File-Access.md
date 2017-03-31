Restating some of the 'getting started' document, but more formally:

  from pydbus.bus import SystemBus
  bus=SystemBus()  # or SessionBus() 
  xx=bus.get(...usual arguments...,translation_spec=<TranslationDictOptions>)
  
  Where <TranslationDictOptions> is one of:
  
  True  -->   Look in pydbus' built in translations subdirectory for a module
              whose name matches the dbus path with _ replacing . and from that
              module, use the dictionary in it with the same name as the module.
              e.g. org_freedesktop_NetworkManager

  'module_name' -->  import the module 'module_name', use the
              dictionary with name matching the dbus path with
              _ replacing . So 'my_module' containing dictionary
              org_freedesktop_NetworkManager = { ... }
              
  translation_dictionary --> A dictionary object in the format specified
              below

  
Moving on, the translation top level specification, usually a dictionary named like
org_freedesktop_NetowrkManager = { ... }  and passed to pydbus as described above is:

{ 'dbuskeyname' : <dbus_key_spec defined below> ,
  'anotherdbuskeyname' : <another dbus_key_spec defined below> ,... }

e.g. Tne 'NetworkManager' dbus spec for path org.freedesktop.NetworkManager has
a key 'Connectivity' that is a property, and not a signal or method also. This
level captures the use of 'Connectivity' for any purpose, doing something for
whether it is used as a property, method or signal is in the value dict
described in the next section. So the above would be:

translation_spec= { 'Connectivity' : <dbus_key_spec> }

A sample program fragment to access that, and jumping ahead a bit:

    from pydbus.bus import SystemBus
    bus=SystemBus() 
    nm=bus.get('org.freedesktop.NetworkManager',translation_spec={
    'Connectivity' : { 'signal_py_to_dbus' : <content defined below> })
    print(str(nm.Connectivity))

would print a string describing the connectivity.  But

from pydbus.bus import SystemBus
nm=bus.get('org.freedesktop.NetworkManager')
print(str(nm.Connectivity))

would print an integer.

-----------------------------------------------------------