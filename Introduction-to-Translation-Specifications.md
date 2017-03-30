_This document assumes you are familiar with ['Basic Python D-Bus Usage'](https://github.com/hcoin/pydbus/wiki/Basic-PyDbus-Usage)_

# The Translation Guidance Specification

Each dbus path in need of translation guidance in order to appear as though the service was written in python to begin with associates the dbus path name to a translation structure.  Whether that structure is passed as a parameter when access to the dbus path is first requested, or fetched from the translations pydbus subfolder, the structure specification is the same. 

### Advantages of file-based translation guidance specs.
If the dbus service in question has components that require the use of the "_match_function" facility (usually calling user or library functions to contain several arguments in one python class instance), using a file based system encourages a good practice: including the functions the particular specification needs with the spec itself.  It's a good idea whenever possible if only for maintainability.  **Beyond the python code in the spec, that file is understood by all pydbus users to be the one place everything there is to know about understanding that service in the python context may be found.** 

Whether that includes exhaustive details about the 'pythonic way' to access every key the service supports, or just how to understand the related general-use service publication document in the python context documenting only the python enhancements: A python user of the dbus spec knows to start there.  Don't let them down.

Argument based translation specifications have value during development, and for dbus services that are entirely 'in house', with no intent to publish for other developers to access.

### Overview
Before reading further here, get a feeling for how all this goes by giving a little attention to a few existing specifications in the translations subfolder of pydbus.  Not for detail, but a general idea about the structure and organization.



With that, what follows is the specification for the translation structure
understood by this package, described 'organicly' from general to detail:


---------------------------------------------

top_spec:

        Note: All of the code related to these features is called internally,
        only by pydbus routines, not the users. As such, the documentation in
        the code itself is meant for the maintainers. This specification
        docstring is complete for users.

For each dbus path it is possible to use the same key as the name for a method
and for a signal and for a property.   It's probably not a good idea to do that,
but it is done. So the top level dictionary value associated with each specific
dbus 'key' name describes what to do if the same key string is used in any of
those cases.  The top level dictionary is passed to the pydbus routines as
follows:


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

dbus_key_spec:

The argument to translation_spec MUST be a dictionary or 'None' or omitted
(same as 'None').  The keys of the dictionary are the names of the methods,
properties or signals for which translations are provided, but in two parts,
one for what to do when going from python to dbus, and another for when 
going from dbus to python.  Most users understand a signal would only be
going from dbus to python.  But those publishing dbus servers understand
signals as only going from python to dbus.  So that's why there's both 
capabilities in all three cases.  While all these keys exist and
can define different dictionaries, it is often the case the same dictionary
used for both to and from works for properties, and any keys that have
signals or methods that require or return the same argument types and
order.

The values of
the dictionary understood by the base version of the translation routines are:

{ 'method_py_to_dbus': to_dbus_dict_described_below,
  #used when calling a method or publishing a reply

  'method_dbus_to_py': from_dbus_dict_described_below,
  #used to process method return values or accept published method arguments

  'signal_dbus_to_py': from_dbus_dict_described_below,
  #used to accept information when receiving a signal

  'signal_py_to_dbus': to_dbus_dict_described_below,  
  #used when sending a published signal
  
  'property': property_dbus_dict_describied_below
  #used both for setting and reading a property
  }

Note: In the rare case there is a need for a different spec for when
getting and another for setting a property, the keys: property_dbus_to_py
and property_py_to_dbus can be specified, and if so, they override any
value set in property.

If any of the above are not members of the translation dictionary, then the
arguments passed to/from the dbus should any of the associated events occur are
unchanged, they are as they would be if no translation capability existed. 
Any other key/value pairs are ignored, but may be used in the future.

The above is implemented in the __init__ code in PydbusCPythonTranslator 

---------------------------------------------


Note: when an argument to/from dbus is described as 'unchanged' below, take that
to mean 'what pydbus would have done had no translation been requested', not
'nothing'.  That is: When flowing from dbus to python, what the GLib
variant.unpack() created.  When flowing from python to dbus, Whatever the Glib
Variant parser does with the to dbus direction introspection string and the
caller's arguments.

The format for the variables:

  to_dbus_dict_described_below, from_dbus_dict_described_below, and
  property_dbus_dict_describied_below named above  
  
  are at the time of this writing the same. 
  
per_key_use_type_arg_position_spec:
  
  Here, knowing the dbus path, and the key name of interest in the path,
  and whether we are reacting to arguments passing to the dbus for a method,
  from the dbus relating to a method, and etc for property and signal: we
  describe what is to be done, if anything, to each of the arguments named
  in the specification of that call. It is a dictionary with
  case insensitive strings matching the desired dbus 'key' name (e.g. 'AddConnection')
  with values as follows:

  
      None - does not examine or alter the arguments flowing
              to or from the dbus, the same as if the method..,
              signal..,property keys were omitted. Omitting a key
              name altogether is the same as including it with a
              value of None.
    
      A dictionary - as follows:
          { <zero based number indicating the argument from left
             to right to translate>  :  <translation guidance>, #value described below
            ... }
           so { 1 : single_argument_translation_guidance } would leave arguments
           0, 2 and up unchanged, and would use 'single_argument_translation_guidance'
           defined below, to manage the translation.
           
      A list or tuple is a convenience for the dictionary
          { list_index : list_content_at_index }
               
      Anything other than None or a dictionary, call it 'convenience':
          the same as if passed:
          { 0 : convenience }
          this, as there are basic translations that do not call for dictionaries.
          In other words, defined 'convenience' can be replaced with any
          single_argument_translation_spec described below other than the dictionary
          type.  This is included as so many dbus arguments are single valued simple
          number <-> string mappings it makes for better readability.
          
-------------------------------------

per_arg_translation_spec:

    Here defined is the 'main work' of the translation module: What to do with
    a particular argument in a call with possibly other arguments, to a method,
    signal, or a property, knowing whether the direction of the data is to or
    from python re: dbus traffic.  These are the values of the dictionary keys
    <translation guidance> named above, and just called 'guidance' below.
    
    NOTE: If the direction of data is from python to dbus, and the introspection
    string contains a 'v', be sure to read "Special Cases 2" below after
    reading the main definition.
    
    
        None - Do nothing, as if the request to process this argument was omitted.
        
argument_naming:

        Summary: non_container_arg <--> { '_dictkey' : str(non_container_arg) } 
       
            if guidance is a non-container type (int,string..):
        
            Name the argument position, change to providing
            an argument dictionary on the python side instead of 
            an argument list. Create optional defaults for 
            missing entries. From dbus to python, optionally
            add names and values not provided by dbus. For method
            calls, optionally use the same dictionary object
            call and return.

           Here we define an optional facility to free the python programmer
           from retaining the useless knowledge of which argument goes in what
           dbus argument position, and also allows naming each of the dbus
           arguments used in a method or signal (or property, but as there is
           only ever one, it's redundant to the property name).
           
           One might imagine a class with many well named variables then passing
           vars(instance) as the argument to any number of dbus methods without
           further ado, trusting the translation to ignore whatever it doesn't
           need and arranging what it does need in the order the dbus routine
           wants and in the format it's looking for.
           
           Not so useful for single valued signals, methods and properties,
           but very useful for more complex calls.
           
           Let's call the passed in non-container (almost always string) 
           guidance value 'argument_name'.
           
           When going from python to dbus, instead of the usual arguments expected
           by the dbus recipient, expect exactly one dictionary with members:
           {argument_name : <the variable that would have been in that argument position> ,...}
           The translation routine will call the dbus proxy with an argument list built
           with the values in the dictionary ordered in the variable position associated
           with 'argument_name' in the translation spec.
           
           Note: If even ONE translation argument_name position is specified,
           any missing specifications for other arguments will be replaced by an
           integer equal to the 0 based index of that argument position as the
           dictionary key and the translated dbus value as the argument when
           going to python, and

           Any omitted argument position/name when going from python to dbus is
           called as if { <argument position> : None } was included.
                  
           So, a dbus method that takes/returns two arguments, with a translation spec:
           { 'MyDbusKeyNameLikeAddConnection', {'method_py_to_dbus': { 1 : 'foo' }, 
           #'foo' is not a container, so it is the name used for argument position 1
           {'method_dbus_to_py': { 0 : 'bar' } } }  
           #'bar' is the name used when argument position 0 is meant.

           would expect as an argument from python to dbus not the arguments themselves in a 
           fixed order, but instead one dictionary with
           { 0 : <whatever arg 0 is expected> , 'foo':<what would have been next after the first argument> }
           n.b. if the 0: ..  key value pair was omitted, the original pydbus function would be called with arguments
           (None,<what would have been next after the first argument>)

           and return from dbus to python a dictionary (not a tuple or list): 
           { 1 : <whatever the response in arg position 1 was> ,
            'bar': <whatever the response in arg position 0 was}
           n.b. the spec did not include a name for argument position one, 
           so the translator uses the argument position number as the default
           name.
           
           Note: when defined in this way, the variable content itself is as
           pydbus would have done with no translation.
           
        Moving on:
        
        Here is a 'convenience feature' that does in a shorter form 
        what the full dictionary structure could do with more typing:
        
        Summary: Guidance (a,b,c) or [a,b,c] is shorthand for
            { 0 : a, 1:b, 2:c, "_from_python_to_dbus" : False }
                   
            If the guidance is a tuple or a list for a argument position, and
            not a full dictionary spec, when going from dbus to python,
            replace the dbus argument with guidance[dbusargument]. If evaluating
            guidance[argument] results in an exception, None is passed to
            python.
            
            When going from python to dbus, replace the python argument with
            dbarg such that argument = guidance[dbarg].  In cases where more
            than one argument results in the same guidance[argument] the result
            will be the highest argument. If the string from python has no
            member in the tuple, an exception is thrown.
    
            n.b. The 'inverse' map (in which python arguments result in dbus
            integers used when going from python to dbus is
            computed once, the first time the inverse map is used. It is this way:
            inverse_map = { guidance[arg] : arg for arg in argument}
            
            Feature: If an element in the list or tuple is a string, when
            going from python to dbus the string is not case sensitive. 
            When going from dbus to python, the result is as in the list or
            tuple.
            
            Remember: This specification is ALWAYS given as a tuple or list
            with members being the python representation, and offset being
            the dbus equivalent --- even if the only time it's used is when
            going from dbus to python. 
            
            The list/tuple facility above is the easiest way to specify short
            more or less one to one maps between a reasonable python object and
            what dbus is looking for that 'stands for' or 'means' that object.
            Most often it's just ('what 0 means','what 1 means', ...) when the
            list is short with no gaps, (or None is used to fill a gap and you know
            what you are in for)
            
            Note however, there is no way give the argument position described in
            this shorthand a name, so doing this shorthand blocks the use of passing
            arguments as dictionaries.
        
        Moving on Guidance Dictionaries:
        
        The most capable facility is when the guidance is a dictionary.
        There is a basic most often used option, out of which many enhancements
        can grow.  
        
        Arguments: old style lists, class instances or dictionaries?
        
        Much as the old style functions had foo(x,y) vs
        the new foo(whatthatis=y,whatthisis=x) 
        
        By default, the methods and signals expect the arguments to
        be in the order specified by the dbus service in use.  But:

        if the pair:
        
        { '_dictkey' : 'name for what the argument in this position is for' }
        is included, it is expected a single dictionary will be passed and returned
        as the arguments with keys equal to the names in the pair above, and
        values as the desired info to pass to the function.  It must be included
        for all arguments if included once, or an exception is thrown.
        
        xor if the pair:

        { '_attributename' : "attribute for this argument"} -- arguments will be passed as 
                class instances where the attribute name will be associated with this argument
                position.  It must be included for all arguments if included once,
                or an exception is thrown.
                
        _attributename and _dictkey can't both appear in the same method or signal.
        
        While, technically, this could be done for a property, there seems little point
        as there ever is only one argument.
                
        This feature, combined with passing methods and signals classes or
        dictionaries instead of argument lists makes it possible for the python
        programmer to not have to remember argument order.  It's also a boost to
        maintainability, since spec changes can be expressed in the translation guidance
        without disturbing established code.
        
 However,
        if the dictionary has certain specific members, it is interpreted very differently
        as follows:
        
        -------------------
     
    Integers used as 'flags': packed collection of booleans and/or smaller integers:
    
        Why do this?  So a user can set a property, call a method or get a signal
        with a simple name or collection of simple names when otherwise
        the user would have to comprehend all manner of 'anding' and 'oring'
        and otherwise keeping track of variables that are 'mask bits' and the 
        like.
        
        If there are no special members indicating differently, the result is a
        1 to 1 mapping of return values to pythonic (usually string) equivalents
        described in detail above. However, including optional key/value pairs
        changes the meaning as follows:

        { '_is_bitfield' : True } changes the interpretation.
        
    Summary:
        Guidance Translation Dictionary:
        
        { '_from_python_to_dbus' : True }  -> default is { <number stuff> , <label stuff> } 
                                this changes guidance to { <label stuff> , <number stuff> }
            Note: { '_<special_instruction>' : <setting> } is ALWAYS in that order.

        Argument Passing Format Control:

        Default: In order as published in introspection string and service spec. 
                Best for properties. 
            XOR
            So users don't have to manage what argument goes in which position:
        { '_dictkey' : 'name for what the argument in this position is for' } --> arguments will
            be passed as dictionaries, use the above as the key for this bitfield.
            XOR
        { '_attributename' : "attribute for this argument"} -- arguments will be passed as 
                class instances where this attribute name's value will be associated with
                this argument position.

        Arguments python->dbus can be non-container, list with #namefornumber as ('namefornumber',number),
            or dictionary.  Missing labels as keys presumed 0/False.
                  
--
     
      Recap:
      
        So far, we have a way to give a name to an argument and otherwise leave it unchanged
        so that we can pass and expect something that acts like a dictionary as an argument
        that has keys for the names needed and lets these routines keep track of which
        one goes in what dbus argument position.
        
        We have a way to treat integer arguments that aren't used for arithmetic as strings that
        describe the situation (instead of a number that means a string the user has to keep
        track of that describes a situation)  And also a way to spare the python user
        having to figure out how to pack and unpack which bit in an integer 'means what'.
        We can also give these argument positions names to enable passing methods and
        signals a single dictionary instead of keeping track of which argument goes in 
        what spot.
                 
        Yet to come, what if the argument is something we want to do translation
        work on, but it is a containter type? List, Tuple or dict?  What if it
        is a container that has other containers inside it?
        
    ------------------------------------------------------------------------------------------
    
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