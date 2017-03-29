Welcome to the pydbus wiki!

tl,dr: When opening access to a dbus path, if you enable a dictionary for these
routines that describes anything special about it, all the dbus-specific issues
are invisibly managed so well it's very hard to tell the difference between a
local python method, property or signal vs. one handled by a partner over the
dbus. Given a well written translation spec, the user need know nothing further
about dbus operations.