 ` from pydbus.bus import SystemBus`
  `bus=SystemBus()  # or SessionBus() `
  `xx=bus.get(...usual arguments...,translation_spec=True)`
  `#any use of xx will need only python standard classes and variables.`
  
If you want to understand how the translation treats the particular
service you want to use, read the file whose name is the dbus path
(e.g. 'org.freedesktop.ServiceIWant') in the 'translations' directory
beneath this pydbus code.