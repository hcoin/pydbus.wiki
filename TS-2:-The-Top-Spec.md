

For each dbus path it is possible to use the same key as the name for a method
and for a signal and for a property.   It's probably not a good idea to do that,
but it is done. So the top level dictionary value associated with each specific
dbus 'key' name describes what to do if the same key string is used in any of
those cases.  The top level dictionary is passed to the pydbus routines as
follows:
