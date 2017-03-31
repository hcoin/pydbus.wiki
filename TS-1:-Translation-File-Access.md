Restating some of the 'getting started' document, but more formally, a typical pydbus startup pattern is:

`  from pydbus.bus import SystemBus`  
  `bus=SystemBus()  # or SessionBus() `  
  `xx=bus.get(...usual arguments...,translation_spec=<TranslationDictOptions>)`  
  
  Where \<TranslationDictOptions\> is one of:
  
* True: Look in pydbus' built in translations subdirectory for a module
whose name matches the dbus path with _ replacing . and from that
module, use the dictionary in it with the same name as the module.
e.g. org_freedesktop_NetworkManager

* 'module_name':  import the module 'module_name', use the
dictionary with name matching the dbus path with
_ replacing . So 'my_module' containing dictionary
org_freedesktop_NetworkManager = { ... }
              
* translation_dictionary: A dictionary object in the format described in the next section.

 