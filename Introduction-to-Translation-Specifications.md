This package calls for a translation structure for each dbus service
string, e.g. 'org.freedesktop.NetworkManager.Device'.  Each translation
structure is a dictionary with the case insensitive dbus 'key' name,
e.g. 'AddConnection' has as a value what, if anything, the user wishes done with
when moving data to or from the dbus for the related reason (call to a
method, interpreting signal dbus values, etc as noted above.)

The translation structure object is passed once, at the time the
user calls on pydbus to establish a 'proxy' dbus connection. While
reading the following consider looking at any finished translation 
example for examples.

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
        
        Now: On to the specific translation capabilities
        
        Let's start with the most often used one, dealing with 
        integers that are not used as numbers, but to express a certain state
        or condition, or as a collection of related booleans as different
        powers of 2 and similar.
        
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
        
        This is the end of the one integer <--> one usually string spec.  However,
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
                  
        Bitfield specifications:
        
        { <number> , 'label' }  --> matches on / sets the on bit(s) of number,
                                    without regard to any other bits.
        { (<number off>,<number on>), label } matches only when bit(s) in off
                                        are 0, and on are 1. Sets only 'on'.
        { <number> , ('labelfor0','labelfor1', .. } --> treat the on bit(s) in number
                                        as if consecutive, use the result as index.
        { (<number off>, <number>) , ('labelfor0','labelfor1', .. }  Same as above,
                                        but only if dbusval&<number off>==0
        { <number> , '#label_for_mini_int' } --> As above, but assign the index itself
                                        to the label. Convert bit(s) to zero based int.
                                        Note: bits need not be consecutive. Easiest way
                                        to have name appear whether on or off.
        { (<number off>, <number>) , '#label_for_mini_int' } --> same as above
                                        but only if dbus&<number off>==0.
        Note: When going to dbus, <number off> fields are ignored as the
        eventual value sent is a series of one or more 'or' operations starting with 0.
        When going to python, an dbus value failing the <number off> test which is
        to return a number will not be present unless "_show_all_names" is set, below.
        
        Specials:
        { (-1,0) , 'name for 'all bits off' } -- does not affect '_everything_else'.
        { '#everything_else', '#the name of your catch-all variable' }
                    Treat all bit(s) not referenced in any way elsewhere as an
                    'and' mask dbus->python, and an or mask python->dbus.
                    Out of range index -> labels go here too, otherwise
                    they throw exceptions. This field *does* obey the
                    _from_python_to_dbus setting like all the other
                    field <-> value specs.
                    
        Dbus to Python Format and Detail Control:
        
        { '_show_all_names': True }  -- Dbus to python, include all the labels
                    as keys, with false values for the non-matches.
        For dbus to python only:
        { "_return_as_list" : True }  arg returned is dictionary unless this is present,
                                      if this is present, return as list, even if only 1
                                      value. Numbers are ('name',value) tuples in the list.
        { "_return_as_list" : 'single' }    return a single non container value, otherwise error.
        { "_return_as_list" : 'shortest' } for pretty-printing, result a non container if possible,
                                            otherwise a list when len()>1

                                        
    
    Detail:
    
        The usual use of this facility is to avoid forcing the python
        user from having to keep track of details having nothing whatever
        to do with the important decisions but all about writing yet
        another bit-fiddling routine.  So we have the usual case of
        '1's bit means this', '2s bit means that', '4s bit means something else'.
        
        However, the waters can get a lot deeper than that.
    
        Reading this, those that are new might wonder what software engineer in
        their right mind would pack booleans and smaller integers interspersed
        in the bits of a single integer? The answer is a requirement for
        projects 'close to the hardware' as seldom do hardware engineers use
        different addresses for each flag for reasons that are really obvious
        given some electrical engineering background. These tend to carry over
        into 'C' code / device drivers, which habit bleeds onto the dbus.
        Probably as far from 'pythonic' sensibility as might be. 
        
        However, there have been 'real world' setups where the state of a bit in
        a position several away from the first of a few materially changes the
        understanding of the first few. Consider a aircraft related setup where
        a bit near the most significant end is
        'true-> display full range, false-> display idle range', and the
        bottom two bits 'speed, 0..3'. A reasonable map would be
        "'off','ground idle','flight idle', 'approach idle',
        'max climb thrust', 'max continuous thrust','military thrust'"
        skipping over lots of bits in between to do with related topics or often
        just marked 'reserved'.  This facility aims to let the translation
        structure writer take what amounts to distraction from the point of it
        all away from the python user's to-do list.
    
        First is described only the format of the guidance dictionary.  After
        that's done, then a description of how to pass such values as arguments
        during a method or property or related call.
    
        Whereas in the last section we had:
        { <a number> : 'what the number means string' } or
        if { '_from_python_to_dbus' : True } is there, then
        { 'what the number means string' : <a number> }
        
        Now, each number is treated as an 'and mask' so that
        only the bits that are a 1 in the number are to be associated
        with the 'what the number means string'. All the entries
        in the dictionary for this argument are considered as being
        part of just one composite number.
            
        Simple 'this 1 bit on <--> this variable name':
            { 0x4 , 'what the 3rd bit position on means' }
        
            So, including two strings in a tuple for this argument
            would result in the 'or' of the integer masks associated 
            with it.  Likewise on the way 'back' to python from dbus,
            every 'what the number means string' is included in a tuple
            when the variable from dbus has a non-zero value when it
            is 'anded' with each <a number> value.
                       
            So far, so good. But what if the number has more than one
            bit on?  For example if the 5th and 6th bit of an integer
            was meant to be understood as its own number between 0 and 3?
            Or, the 6th bit when the 10th bit is 'on' means this or that,
            and when the 10th bit is off means some other two things.
            
        Slightly more complex: '2 or more bits on <--> this variable name'
            { 0x5 , 'what to call the 0 and 2 bit when both are on' }

            The 'what the number means' string now has a changed meaning.
            if it is a simple string, as before, then using it in an argument
            to dbus will turn 'on' all the associated bits. On the 
            way back from the dbus to python, if all those bits are 'on',
            the string will be included in the 'answer tuple'.
            
            It is not an error to include two entries with bitmasks that share a
            bit position in common.  There's little point if only one bit is
            selected in the mask, but there are occasions when a certain
            'pattern' of two or more on bits with one in common 'means'
            something different depending on the 'common' bit being
            on and the other this or that.
            
        What if we also need certain bits to be off, and other on?
            { (0x2,0x5) , 'what to call the 0 and 2 bit on, only when the 1 bit is off'} 
            
            So far, we've discussed bitmasks that act when certain bits are on,
            without regard to whether other bits are off or on.
            If the bitmask position is a two member tuple, an argument is
            recognized as matching when going from dbus to python if the [0]
            element, when 'anded' with the argument, must be 0 and the [1]
            element when anded with the argument must equal the element.
            When going from python to dbus the [0] offset is ignored
            because the base value upon which the final dbus value is
            built is all 0 to begin with.
            
        What about if all 0 means something altogether different?
            { (-1,0)    , 'what all bits off means' }
            
            Note: To include a string that appears only when all the values are
            0, that is, to capture a special meaning that 'all off' has, use the
            pair for the bits (-1,0) which will require no bits to be on but
            also all bits to be 0.

        What if some bits taken together is a number where each has it's own name?
            { 5    , ('what 0 means', 'what 1 means', 'what 4 means', 'what 5 means') }

        How about a way create two names, one for off and another for on, do I
        need two lines  like  { (4,0) , "4 is off" } and { 4, "4 is on" }?
        No. { 4 , ('what 4 off means', 'what 4 on means')}
        
            If the 'what the bits mean' string is a not a string, but a tuple or
            list of strings? Then the first string will be equivalent to 'all
            1 bits off', the second 'the least significant bit on', the third 'the
            bit next left of the last one in the mask on', and so forth. So if
            the two bits in the mask are consecutive, it would seem like an
            entry for a typical integer with a name, number pair for 0, 1, and
            2. But it would be the same if the mask was for the 3 and 9 bit position
            as well-- a four value tuple for both off, 3 on, 9 on, 3 and 9 on.
            
            Now, most of the time, there's just going to be one bit on in the
            mask, so the first entry in the tuple is 'off' or 'false', and the
            next 'on' or 'true'.  When used in arguments, these string entries
            will appear as any other members of the tuple which together makes
            up all the bits of the integer.
            
            This 'string tuple' option is the only way to cause a tuple to 
            be in the argument list when an 'off' condition exists.
        
        Can I have two entries that refer one way or another to the same bit(s)?
            Yes, but be really sure there's no other way.  And test the code
            with all possibilities because the results are often not obvious.
            
            
        What if one variable name calls for a bit to be in conflict with
            a different name?
            
            What if when going from python to dbus, one guidance entry
            requires a certain bit to be both on, and another off?
            A: On wins. 
            
            Suppose one entry uses a bit in a number, but another 
            uses the same bit in an and match test?  It works, but
            take care if providing names for each number there
            are enough names to cover all the cases.  
            
        I want one variable name to hold more than 'this matches' like
        a small number, or 0/False, 1/True. A 'mini-integer'
        out of certain bits?  I don't want a name for off and another
        for on. Or four different names to express two bits. One only.

            { <some bit or bits> : "#Result as 0 based integer" }
            
            We see often in hardware device i/o control registers, some of the
            bits 'stand for' this or that condition, but a couple here or there
            are actually to be understood as simple unsigned integers but with a
            much smaller maximum?  Even just one bit to be understood not as
            on/off but used as the integer range(0,2)
            
            In these cases, instead of 'what the number stands for' as a string
            which will only deal with bits as such described above, or a tuple
            of strings wherein the first one 'means' 0, the second entry 'means'
            1, etc. begin the string with a #. so { 0x6 , '#numberbetween 0 and
            3' }
            
            The name of the variable when used does not include the leading #.
            

        Is there a 'catch all' way to collect in one place any bits not
            otherwise defined?
            { '_everything_else', '#the name of your catch-all variable' }

            If instead of a bit mask or tuple for (off bits, on bits),
            the string '_everything_else' is used, then it expects a single
            #nameforthatvariable as the name. 
            
            When going from python to dbus, if in a list or simple string the
            value will be 0 (it will be ignored). In a dictionary or tuple, the value
            will be 'ored', as is, with the final integer computed above.
            
            When going from dbus to python, any bit that is not mentioned
            anywhere else in the dictionary will mask the to python variable and
            the result returned as the value for this key.  Note: a { ( <these
            must be 0>, <these must be 1>) , "Here's the name for that" } entry
            removes all both the 0 and 1 bits mentioned above from the
            'everything else' bin: EXCEPT { (-1,0), "all off name" } which does
            not affect the 'everything else' variable content. 
            
            Why? This feature exists because sometimes dbus values are mapped to hardware
            registers meant to be read, changed, then written, set up with bits that
            are to be 'unchanged' upon writing but not defined by the manufacturer.
            Just including this key in the bitfield guidance and then using the same
            argument dictionary on the way in and out takes care of this situation.
            
        Is there a way to alert if there are bits set that aren't described in the
            list?  Yes.
            
            Test for the _everything_else variable to be non-zero when going
            from dbus to python. So this can be used as a check to alert there
            are non-zero bits that weren't otherwise defined in the guidance.

        When going to the dbus, any bit not explicitly set to non-zero will be zero.
        When going to the dbus, variable names are not case sensitive.

            
        Bitfield Argument Formats:
        
            There are several ways to structure the argument when
            traversing from python to dbus. 
            
        Python to Dbus:
        
        All these formats are always recognized.
        
        One string:
        
            If passed a string, only the 'on'
            bits for that string are set. If a #variety variable representing
            an integer appears, 0 will be the value used for it.
        
        A list or tuple containing only strings:
            
            If passed a list or tuple, all the on bits associated with each member
            are 'ored' together.  If a string that represents a mini integer
            appears, 0 is used as the value.  
            
        A list containing any mix of strings or (name,value) tuples:
        
            If in a string list or tuple, a list a sub-list or sub-tuple appears as a member, the [0]
            entry is taken to be the name of the variable, and the [1] entry the
            value to use.
            
        A dictionary:
        
            If passed a dictionary from python, the names for the variables are the keys
            and the values are the state of that key. 0/False/None, 1/True, 2, 3, 4...
            
            What if I leave a key out that has a definition?  0/False will be used.
            
            What if I put in two values that affect the same bits?  
                We assume you meant it.  Be sure if such is coming
                from dbus to python there is at least one entry
                in the guidance that will match the combined ored
                result.

            
            When going from python, unrecognised strings throw exceptions.
            
            When going from dbus to python for 'mini integers' wherein
            each value 'stands for' a string, and there is no entry in the
            list for the dbus value returned, none of the string names will appear,
            and the #variablename associated with '_everything_else' if such
            exists, will include those bits.  If there is no _everything_else
            variable, and when there is no entry in a list for a dbus variable
            included in a bit mash:  an exception is thrown. 
            
            
            
            There are a few special cases left to define.
             
               
     Dbus to Python:
     
        When passing arguments to dbus from python, almost all formats are accepted. But,
        with so many possibilities, what can I expect the dbus to return in these situations?
        
        The default to-python argument format is a dictionary that: 
        
    'Just the True things':
    
        will always have a { 'variable_name' : True } entry for on or
        (off, on) variables that match.
         
        will always have a { 'variable_name' : <integer value> } entries for
        variables that have a #variable_name specification in the dictionary,
        even if the value is 0.
        
        will always have a {'variable_name' : True } entry for exactly one
        of the names in a list given to coorrespond 1 <--> 1 to a mini-integer.
        
        That's the default.  It is possible to change that.
    
    'Everything, either way':
        
        It in the guidance the pair { '_show_all_names': True } appears,
        then the dictionary returned will list every variable named in the 
        guidance, with value False or True, or if a mini-integer that value.
        
    'I want a list with possible tuple pairs for mini-integers':
        
        If in the guidance the pair { "_return_as_list" : True } appears, a
        tuple or list, even if there is only one thing in it, or possibly
        nothing in it will be returned. Mini-integers appear as tuples
        within the list ( variablename : mini-int value )
        
    'I know there's only ever going to be exactly one match, either 
        exactly one mini int, or zero or one variable matches. I
        don't want a container.  I just want to be able to set
        and read a property of this sort using the variable name
        and let this thing figure out what bit to fiddle it in.
        
        If { _return_as_list : 'single' } appears, the list above is computed,
        and if it has length 1 the [0] value is returned, if length 0 -> None,
        otherwise an exception is thrown. Very useful for those situations where
        it is certain that at most one bit in the field is to be on. In this
        case, if no bits are on, 'None' is returned to python from dbus.  In this
        case the name associated with a mini-ints used as a number 
        will be included iff the number is !0.
        
    'I want the shortest possible non-dictionary result, it's all for
    pretty printing and I don't want to show containers of one thing':

        If { _return_as_list : 'shortest' }
    
    Then if _return_as_list : 'single' throws an exception, 
    return_as_list = True is used.
     
        
    This is the end of the { '_is_bitfield' : True } section.
     ----------------------------------------------------------------------------------------
     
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
            
    -------------------------------------------------------------------------------------------
    Special Cases.  Buckle Up.
    ------------------------------------------------------------------------------------------
Special_cases:
            
    Special Case 1: Instead of one spec per argument: handle all the arguments in a single call.

        There are occasions when the dbus message setup will not include all the
        necessary information to create a complex class instance in one
        argument. For example, instead of format au in one argument, when it is
        known the array will be always exactly two elements long, the format
        might be 'uu' where both of them together are required to create a class
        instance.
        
        The translation setup here would be invoked one time for the first
        and another time for the second but there's no way any function
        could succeed because neither has all the information it needs.
            
            
        If 
        
        the translation dictionary for what would have been
        the __first argument__ contains the pair
        
        { "_all_arguments" : True }
        
        Then:
        
        The translation system will make a list of all the arguments, in order,
        pass that list as if it were the first argument to the one and only top
        level translation dictionary, and return the result of that translation
        which should be a list of the same length.  That single routine will be
        passed the entire introspection string.  
        
        Mostly used when creating a class instance that calls for two argument
        positions, using the _match_to_function option that gets all the arguments,
        and (usually) returns a class instance(to python), or, from a class instance generates
        what would have been the argument list (to dbus)
        
        Note that even if this is used for single valued methods/etc, the input
        will be a one member tuple and the output is expected to be a tuple.
        
        
    -------------------------------------------------------------------------------------        
    
    Special Case 2:
    
        There exists a very nasty meaning asymmetry in the dbus architecture.
        
        It arises when going from python to dbus when the dbus introspection
        string contains a 'v' meaning GLib Variant. Variant is pretty close to
        the python idea of object, the actual content could be anything from a
        big list of things.
        
        This is not a problem when going from dbus to python, as each variant
        has within code that describes what it is about, and so has the
        information necessary to express it as a native python type.  This is
        done automatically by the unpack routine before the translation
        functions are called and is what pydbus returns when no translation is
        asked for.
        
        So, it is baked in to the message how to set it all ready
        for the next level to deal with.
        
        Not so going from python to dbus in the case the published dbus
        specification has a 'v'.  Even though the published dbus server
        specifications, the ones that use the 'v' in describing how to
        package message to them, have documented specific variables in
        a specific order they expect the 'v' to contain:  That information
        is incomplete even when adding the types and structure of the 
        arguments themselves to the information in the introspection 
        string.
        
        While the arguments themselves and the introspection string is
        enough to pack up a 'valid' or 'syntactically correct' dbus
        message, that's no assurance that the conversions of items
        that have many legal possibilities is something the dbus
        message server is capable of handling.  There are a great
        many examples of this, here are a few:
        
        The introspection string is a 'v', the argument is a string
        of length 1.  Is the recipient expecting a character or a string
        type?  No way to tell given just this data.
        
        The introspection string is a 'v', the argument is an int.
        Is the recipient expecting a signed or unsigned value? 
        An 8, 16, 32, 64 or other sized integer?  Big endian or
        little endian?
        
        The introspection string is a 'v', the argument is a floating
        point number.  Is the recipient expecting a double or a float?
        
        And so on.  While there's but one way to pack a list, tuple
        or dict given a 'v', there's lots of ways to do the right thing
        via dbus only to have the far server fail to process it. 
        
        The introspection string a{sv} or a{sa{sv}} is often seen as in dbus
        server specs even when there is but one legal way for the types the v's
        contain that the recipient is capable to understand in the message.
        
        So, these translation routines require the translation dictionary writer
        to provide the missing link: how to turn the 'v' into what it is the
        other side actually can manage correctly.
        
        And, should you be very confident the other side can handle
        any legal dbus message matching the spec, you don't need to
        read any further.
        
        1) To dbus 'v' values MUST be translated by dictionary formatted
        entities, the shorthand forms mentioned before that in this document
        will throw an exception.
        
        2) The very first top level dictionary in any introspection string
           with a 'v' SHOULD have a key,value entry. For each direction and
           type of call, the _variant_expansion value(s) are built into
           one list, then applied to the introspection string.  It's
           up to you whether to include everything in the _variant_expansion
           key/value pair in arg[0], or in the specific key/value pair in
           the argument position in which you expect to find a 'v' in the
           matching bit of the introspection string. However it gets built,
           the whole built directive to understand any v in the entire 
           introspection string is applied against the entire string
           before any argument processing occurs.
           
        How to understand a 'v' when going from python to dbus
        in an introspection string is defined this way:
        
        {'_variant_expansion' : "<vinfo> [,<vinfo>]* } each <vinfo> expands as
        defined below to describe what should be done with the first v from the
        left, the second v (if any) in the intropection string, third, etc.
        
        <vinfo> expands to  <guidance>[/<guidance>]* where <guidance> is an
        introspection string that actually describes what the recipient expects
        to see within the variant in question. With no v. These routines will
        create a variant in the spot the introspection string calls for, then
        fill it according to the guidance given in the string above.
         
        The reason for multiple guidance options is that, well, seldom though it
        be done, variants may be true to the name and so on different calls
        contain different combinations of containers, strings, ints, etc.
        
        If the attempt to use the first guidance string throws an
        exception, the following string is attempted, and so on until either one
        works without an exception or an error is thrown because there are no
        more.
        
        When the system finds a '_variant_expansion' key, 
        every v in the introspection string, from left to right,
        is replaced for purposes of these routines with 
        v:<vinfo>:  before the first argument is processed,
        and only when going from python, to dbus.
        
        If there is no _variant_expansion key, all the v's will
        be replaced with v::  if there are not enough vinfos
        to match all the v's in the string, the remaining will
        be replaced with v::.
        
        These routines treat the modified v:<vinfo>:  as a unit as though it was
        just the v in the instrospection string arguments passed to these
        translation routines. (The unmodified introspection string is retained
        for all uses outside these routines.)
        
        3) If the arguments are to be managed by function calls using {
        '_match_to_function' : True } then it is up to that function to manage
        the possibilities and details. Nothing further in this section applies,
        however the introspection string passed to the external function will
        be the modified v:: one.
        
        The explanation below uses phrases like 'a{sv}' is parsed as as a{su}'.
        While that is so, the actual data passed to dbus does not pass a 'u', it
        passes a variant that contains a 'u'
        
        All this is so because without guidance, a python list with 
        two integers would be by default packed as ai, when it is
        completely possible the recipient is expected au and rejects
        the ai (e.g. the network manager parsing a network address/prefix
        combo).
        
        So the string {'_variant_expansion' : "u/s,s/(i)"}
        applied against the introspection provided string "ava{sv}' would be
        broken into two argument calls: av and then a{sv}.
        This would attempt to parse the first argument with infomation
        av:u/s: first as an au, and if that failed, an as. In either
        case the result would be an array of variants with only the content
        differing.
        
        The second would be parsed first as a{ss} and if that failed a{s(i)},
        again with the ..s or ..(i) would actually be packed as a variant
        containing an s or a variant containing a tuple holding ints.
        
        
        If there is the '_variant_expansion' key, and the value is anything other than 
        a string, or is v:: the system will attempt a default parsing. Lists become
        arrays, tuples are tuples, dictionaries are arrays of dictionary entries,
        strings of any length, including single characters, are strings, floating
        points are doubles and ints are unsigned 32 bit values, boolean is bool,
        and None argument elements are parsed as 0, false, '' etc.
        
        If this parsing is acceptable, just include
        {'_variant_expansion' : None }
        
        If a <vinfo> is empty, e.g. ',i' the first variant would
        get the default parsing above (functions would see v::),
        the second would parse a signed integer and convert it
        to variants contining an int.
    ---------------------------------------------------------------
    Special Case 3:

        { '_forced_replacement' : <whatever> }
        
        A convenience instead of having to write match_to_function methods that
        simply ignore the arguments and return a constant.

        From python to dbus, <whatever> replaces the value supplied at call
        time. If more sophistication is required, use the _match_to_function
        facility.
        
        From dbus to python, ignore the dbus value returned and replace it with
        <whatever> to the python caller.
        
        Handy for occasions argument positions hold per-run constants. Version
        numbers, hostname strings, system property or capability, etc. With this,
        the user only need bother with actually possibly varying arguments.
        
        The system will correctly handle None or False as an argument.
        If present the variable will be replaced with None or False.
         


    ----------------------------------------------------------            
            
     Fully implemented translation specs for well known dbus interfaces
     renders the dbus 'fully pythonic'-- meaning anything that's a class
     is aggregated into an instance of the class, all variables have names
     and are numbers only if used as an offset from 0, and it's possible
     to just pass an instance of a class that has the necessary variables
     as members to any method, property or signal and the system will
     figure out how to pack it up and send it off.