# Guidance:     { \<dbus int-like item\> : \<what that item means in python\> }  or
#               { \<what that item means in python\> : \<dbus int-like item\> }

## Typical Use: dealing with integers that are not used as numbers, but to express a certain state or condition, or as a collection of related booleans each a different power of 2 in the same int, and similar.

Translation Dictionary Example:

`SimplePath = { 'KeyNameForLocation' : { 'property' :  `
    `{ 0 : "at a store" },`
    `{ 1 : "in my office" },`
    `{ 2 : "at the airport" },`
    `{ 3 : "at home" } }}`

`from pydbus.bus import SystemBus`
`bus=SystemBus() `
`mydbuspathobject=bus.get('my.dbus.path',translation_spec=SimplePath) `
`assertEqual(mydbuspathobject.KeyNameForLocation,'in my office')`


Python user writes:

mydbuspathobject.KeyForLocation = 'at a store'

D-Bus service assigned to object mydbuspath with introspection string 'i' in argument position 0 sees:



   Now: On to the specific translation capabilities
        
        Let's start with the most often used one, 
        
        In the case each value of integer 'stands for' a meaning described
        in a string, create the dictionary this way if specifying what should
        happen when going FROM dbus and TO python:  
         
        { <dbus returned value key> : <pythonic interpretation of returned value> , ...}
        
        so 
                
        { 1234 : 'whatever1234means' }.
        
        With that, if one does pydbusitem.property='whatever1234means' will
        result in a dbus call replacing that argument with the integer 1234.
        str(pydbusitem.property) will not return 1234, but 'whatever1234means'.
        
        Style suggestion:  Many 'C include files' have entries like
    
        typedef { PROPERTYNAME_MEANING1 = VALUE1, PROPERTYNAME_MEANING2 = VALUE2 } ITEMNAME;
        
        Consider a translation entry like  PROPERTYNAME = { "MEANING1" : VALUE1, "MEANING2" : VALUE2 }
        stripping off the repeated parts of the definition.  Python is much better
        about namespaces. This avoids repetitive string content and eases 'pretty printing'.
        
        Likewise typical 'include' file content like
        #define THE_BLUE_FAN_OFF 1
        #define THE_BLUE_FAN_LOW 2
        #define THE_BLUE_FAN_HIGH 3
        #define THE RED_FAN_OFF 4
        #define THE_RED_FAN_LOW 5
        #define THE_RED_FAN_HIGH 6
        with properties RedFanStatus, BlueFanStatus
        
        consider converting to the least redundant possible form:
        
        RedFanStatus = { 4 : "Off" , 5 : "Low", 6 : "High" }
        BlueFanStatus = { 1 : "Off" , 2 : "Low", 3 : "High" } 

        
        If the dictionary includes the key value pair
        { '_from_python_to_dbus' : True }
        
        then the entries are understood as being not {1234, 'whatever1234means'} but
        rather {'whatever1234means' : 1234 }
        
        (If '_from_python_to_dbus' : False } is included, the default first understanding
        is used.
        
        When used as a key, 'whatever1234means' is case insensitive. This is to make
        pretty printing not interfere with whatever capitalization the dbus partner
        is using. So use key names that will appear in the preferred display capitalization
        format.
        
        If when coming from dbus a value has no matching key entry relating it to a python string,
        "UNKNOWN_0x" where X is the hex rep of
        the dbusvalue is returned. 
        
        When going to dbus from python, the value "UNKNOWN_0x..." is parsed always and the
        hexidecimal number after the x used as the value.
        
        HOWEVER: if the dictionary has the key, value pair 
        
        { '_replace_unknowns' : (<string>,<number>) } 
        
        though UNKNOWN_0x.. will be parsed when going
        TO the dbus as described above, strings with no matching guidance values will not 
        throw an exception but instead send the number above. FROM dbus will return the
        string argument above and not "UNKNOWN_0x..." when a number comes from dbus that
        is out of range of the name tuple as the field.

        
        Without a { 'replace_unknowns'...} as above, if a pythonic string value has no
        mapping as a dbus integer, an exception is thrown. 
        
        Feature: TO DBUS: If there is reason not to define every possible value
        as a string, just pass the integer itself and that will be transmitted
        as is to the dbus partner.
        
        WARNING: If providing the same dictionary to both the to and from dbus
        routines and letting this module compute the inverse for the one
        not in the format required:  If  two different keys result in the same
        value, it is NOT DEFINED which of the keys the value will return when
        (if ever) that dictionary is used in the 'other' direction.
        
        
        --------------------
        
        This is the end of the one integer <--> one usually string spec. 