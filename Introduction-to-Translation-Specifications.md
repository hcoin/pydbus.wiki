_This document assumes you are familiar with ['Basic Python D-Bus Usage'](https://github.com/hcoin/pydbus/wiki/Basic-PyDbus-Usage)_

# The Translation Guidance Specification

Each dbus path in need of translation guidance in order to appear as though the service was written in python to begin with associates the dbus path name to a translation structure.  Whether that structure is passed as a parameter when access to the dbus path is first requested, or fetched from the translations pydbus subfolder, the structure specification is the same. 

### Advantages of file-based translation guidance specs.
If the dbus service in question has components that require the use of the "_match_function" facility (usually calling user or library functions to contain several arguments in one python class instance), using a file based system encourages a good practice: including the functions the particular specification needs with the spec itself.  It's a good idea whenever possible if only for maintainability.  **Beyond the python code in the spec, that file is understood by all pydbus users to be the one place everything there is to know about understanding that service in the python context may be found.** 

Whether that includes exhaustive details about the 'pythonic way' to access every key the service supports, or just how to understand the related general-use service publication document in the python context documenting only the python enhancements: A python user of the dbus spec knows to start there.  Don't let them down.

Argument based translation specifications have value during development, and for dbus services that are entirely 'in house', with no intent to publish for other developers to access.

### Overview
Before reading further here, get a feeling for how all this goes by giving a little attention to a few existing specifications in the translations subfolder of pydbus.  Not for detail, but a general idea about the structure and organization.

Note: All of the pydbus code related to these features is called internally,
only by pydbus routines, not the users. All access is via the dbus proxy's published properties, methods and signals.
As such, the documentation in
the code itself is meant for the maintainers.

With that, what follows is the specification for the translation structure
understood by this package, described 'organicly' from general to detail:

Describing whether and how to translate by levels:
1. File organization / dbus paths
1. The signal, method or property keys and dataflow direction in use per path
1. For each key, call type and dataflow direction: the number of arguments and whether or not to translate some, none or all of them.
1. For each specific argument to be translated: whether to name it, what part of the introspection string (data format definition) dbus thinks it should match, whether to translate some or only part of it, whether to call user defined translation functions or built-in translation capabilities.
1. Guidance sections describing different built-in often used specific translation choices.
1. Special Cases



    
    Tuples, Lists and Dictionary  (Container) guidance arguments:
        
        In these cases, the shorthand guidance described above is not available. The
        guidance for dealing with an argument that is a container must be in dictionary form.
        
        
        as ever, to give the argument a name, the
        { "_dictkey" : "argpositionname" } xor
        { "_attributename" : "argpositionname" } 
         pair is available, but only at the top level per argument.
         
        Remember, if you use it once, you have to use it for every argument position and
        from then on all use of the method, signal or property will have exactly one
        argument that is a dictionary with <name>:<value pairs.
        
        Python supports arguments identified by position, name or a combination.
        The initial release of this package supports either all names, or an
        arg tuple.
        
        In order to duplicate the python capability of defaults in the case named
        variables do not appear, the pair 
        
        { "_default" : <whatever> }
        
    
        Will be used for the value whenever the associated name (as either dict item
        or attribute) is not included in the python to dbus arg list. If no default
        appears, None is used (which is usually an error on the dbus). This also
        will be useful for maintaining the functioning of legacy code when new
        arguments are added to dbus keys that older code does not supply.
        
        Likewise, to pass information like version numbers or other constants
        from dbus to python (info in addition to whatever the dbus sent) use
        -1 as the argument position from dbus to python, this value
        will be included in the structure passed to python under the related
        _dictkey or _attributename though it never appear in the info frorm dbus.
    
    ONLY FOR METHOD CALLS:
        If using { "_attributename" : "attribute name for arg position" } object
        style calling procedure in the guidance on BOTH the call side and the
        return side of a method call, the same object will be populated by the
        return call as was passed to the method.  If the same attribute name
        appears in both guidance structures associating (probably different)
        argument positions to the same name, the return call value will replace
        the value used on the way in. Otherwise the return side of a method
        call will add/update other attributes to that object. UNLESS the pair 
        {"_new_return_instance" : False } appears in the guidance.  (Remember,
        all attributes of objects used in these calls that are not mentioned
        in the guidance are ignored. In that way, complex objects upon which
        many different dbus methods might offer services can use the same
        instance.
        
        If using { "_dictkey" : 'key name' } object style instead of attribute
        based above, a NEW dictionary will be returned to hold the responses
        to a method call UNLESS: {"_new_return_instance" : True } appears
        in the guidance.  If True, the dictionary provided to the outbound
        call will be updated with the return values-- if the name provided
        for an argument is the same on the way in as out, or otherwise
        exists in the dictionary if not used by the dbus call, it will be
        updated on the way out. Otherwise it will be created.
        
        Remember: The default for objects is to retain them across
        method calls, the default for dictionaries is to make a new
        one on the return side.  This pair must be specified in at
        least one argument position to take effect. Any 'True' value
        takes precedence over any False value found among the arguments.
        
        Of course, if using the traditional list of arguments on either side
        of a method call, or not matching attribute / dict style arguments
        then the _new_return_instance will be treated as False, even if
        it is otherwise specified.
        
        This feature has no meaning for signals or properties, since
        these are ever only sending information one way per call.
        
         
 
        
        The pair:
        { "_container" : < another entire per_arg_translation_spec > }
        will cause the given translation specification to be applied to every element
        of the container.  The resulting argument will be a container of the same
        sort the argument was.  A tuple if a tuple, a list if a list, a dictionary if a dictionary.
        And in the case of lists and tuples, in the same order.
        
        It is legal to use None as an value argument which will just return as the value the
        untranslated argument container contents.
        
        In the case the argument passed is a dictionary, the above specification will
        retain the keys unchanged, and apply the named specification to the values only.
        
        The entry
        { "_container_keys" : < another entire per_arg_translation_spec > }
        Will apply the named guidance to the keys of the dictionary, while applying
        the "_container" to the values.  If it is not desired to translate the values
        in this case, omit the "_container" entry.
        
        If a container is encountered and the translation specification is anything
        other than a dictionary, or is a dictionary without either a '_container" or if a dictionary
        argument "_container_keys",  the system will proceed as if it was a dictionary
        with the single entry { "_container" : <whatever was there that wasn't a dictionary> }
        
        So, if the plan is to translate all the contents of a tuple or list, or all the values
        in a dictionary, just include the spec for the values.
        
    ------------------------------------------------------------------------------------
    
    So far, there's a way to pass an argument through without change, or optionally, do
    translation work on it if it is an integer that means something else, or optionally,
    work on the contents of a list or tuple dictionary values and/or dictionary keys.
    
    What if it is something else?  For example, an integer that needs to be
    packed or unpacked as an internet address? Or some other translation function
    that can do all it needs to do using one argument?
    
    Moving on, in a major shift, if key,value pair: 
        
        { '_match_to_function' : True } exists in the translation dictionary
        
        all others above are ignored, except {'_name': xxx }

        
        This is the facility whereby dbus arguments are converted into 
        python class instances more complex than the above, and vice versa.
        also any special argument filtering or custom translations can occur.
        
        If this pair is in the dictionary, processing proceeds as follows:
            
        First: the keys are searched for an exact match to the dbus/Glib
            format substring that is meant to describe the argument the 
            translation is to deal with. So if the format string that is an exact
            match for the argument (Such as 'au' as 'array of unsigned')
             
            Treat the value string as the name of a function which will be then 
            invoked (if a string) by (eval(name))(argument, argument_index, dbus_format,to_dbus:boolean) and
            if directly callable: (name)(argument,argument_index,dbus_format,to_dbus) using the
            return value as the argument value returned to the caller. So if the user supplied
            a function def foo(arg,idx,fmt,direction): return str(arg)+" is special"
            
            and a dictionary key value pair:
            
            { 's' , foo } or { 's', 'foo'}
            
            foo would be called as 
            
            foo('string argument',1,'s',True)
            #assuming we are dealing with the argument next right from the first.
            and the dbus variable replaced with whatever foo returns.
            So in this case, every simple string would have ' is special' added to it
            both on the way to and on the way from dbus.
            
            Note: The dbus format for a particular argument is just that portion of the
            whole dbus introspection string that is to match that argument. So 'us'
            would apply 'u' to the first argument, and 's' to the second argument.
            
            If the function can deal with a container, then it can be passed containers
            and match such things as 'au'.  Howvever, it's perfectly legal to use the
            description above to manage containers and if this function call feature
            is specified within a container, each element will be a separate call
            and the format string would be just for that element. So in the 'au'
            case, if called to process the elements of the a (list) container, the
            function would be called for each element in the list and with the format
            guidance 'u'.
            
            
            Exactly likewise if going from python to dbus. The argument to foo
            will be the python supplied one, the return value passed to dbus, except
            the to_dbus variable will be false.  However,
            it is good maintainability to be able to write one function that deals with going
            to or from a python class to keep like semantics together.
            
        Second:
            If there is no key in the dictionary matching the dbus introspection 
            string, all the keys are treated as regular expressions, and the
            introspection string is modified to have the argument index as a prefix:
            
            str(argument_index)+':'+dbus_introspection_arg_format_substring
            
            stopping at the first match and calling that function as above. 
            So:
            
            { '.*' : 'foo' } would convert every return value to the string version
            in the example above.

            if no regular expression matches, an exception is thrown. 
            
            Some functions are included and available by default.  Only the value
            below is relevant, the match keys used are possible suggestions only:

            { '2:u', 'pydbus.to_ipv4_address' } converts unsigned 32 bit byte-swapped integers to
                the python ipaddress.IPv4Address class, only if this is argument index
                2 (third from left).

            { 'au', pydbus.to_ipv4_network } converts the first unsigned value as
                the network address of an IPv4Network class with prefix length = the second value
                without regard to which argument index this is. Other functions are:
                pydbus.to_ipv6_address  -- converts a byte-swapped byte array to the ipv6 address class.
                pydbus.to_ipv6_network  -- converts the tuple (byte-swapped byte array address,prefixlength)
                pydbus.to_ipv6_address_list -- converts [{'prefix':num},{'address':byteswappeduint32},...]
                    to [ IPv6Address, IPV6Address, ... ]
            etc.  To see the full list, look in the translations directory in the pybus
            folder. 
            
          
            
     Fully implemented translation specs for well known dbus interfaces
     renders the dbus 'fully pythonic'-- meaning anything that's a class
     is aggregated into an instance of the class, all variables have names
     and are numbers only if used as an offset from 0, and it's possible
     to just pass an instance of a class that has the necessary variables
     as members to any method, property or signal and the system will
     figure out how to pack it up and send it off.