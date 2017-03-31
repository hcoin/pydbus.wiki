## Argument Specification Guidance Dictionaries
      
The previous sections documented argument specification capabilities available
when the argument specification is a string or list or tuple.  So when it is:

1. A string: names the variable position, so that  
   `myclass.x = 234`  
   `myclass.y = 567`  
   `myclass.z = 890`  
   `myclass.x, myclass.y, myclass.z = path_object.method(myclass.x,myclass.y,myclass.z)`  

   becomes:

   `myclass.data['x']=234`  
   `myclass.data['y']=456`  
   `myclass.data['z']=890`  
   `path_object.method(myclass.data)`  

1. A list or tuple:  for integers that 'stand for' something else so that  
   `myclass.property = lookup_number_for['all good']  `  
   `print(myclass.property2)  `  
   `14`  

   becomes:

   `myclass.property = 'all good'`  
   `print(myclass.property2)`  
   `'what 14 means to me'`  

    
In fact, all the argument specification capabilities written in previous sections
are translation readability convenience features.  The full capability of the per
argument translation specification is delivered when using a dictionary as the
translation guidance argspec, which is described here.  

(Recap: An 'argspec' describes what to do with a particular argument position when used as either an argument or a return value for a particular named method, signal or property of a particular key for a specific dbus path e.g. y in bdus_path_object.key_that_object_publishes(x,y,z).

The following dictionary specification outlines all available translation options.  There are many further convenience and readability features, not least using the same argspec for setting and reading properties, and for method arguments which return values of the same sort. The details follow.

The general form of the dictionary argspec is:

`dictionary_argspec = { \<directive name\> : \<directive setting\> , ...`  
                       `#Then one of the following two styles:`  
                       `\<dbus value match info\> : \<how python should convert it\>, ...`  
                       `#or`  
                       `\<python value match info\> : \<how dbus wants to see it\>, ...`  
                     `}`  
        
### 1. Argument format: default positional, named via dictionary, and class attributes.
        
To offer full python capability, Dbus translations must
be able to offer users more than the default positional arguments.  Pydbus offers
two other ways to define method and signal arguments (and add optional context to properties as well):  dictionary style and attribute style.

1. Default: 'traditional' argument meaning by position in argument list.

    By default, the methods and signals expect the arguments on the 'python side' of any dbus operation to
    to be the usual list with the position of the argument in the list defining its purpose.  The DBus
    side always uses positional arguments as defined by the dbus service spec. If this
    is desired, nothing further need be added to the argspec translation guidance.

1. Dictionary Style:

        If the pair:
        
        `{ '_dictkey' : 'name for what the argument in this position is for' }`  

        is included, it is expected a single dictionary argument will be passed and returned
        on the python side no matter the number of arguments defined by the dbus service.
        
        In that single dictionary argument, the keys are the names given in the
        above _dictkey pair, the values are what would have been in the
        respective argument position had the default list style been used.

        There are three benefits:  Giving the same name in a function call and function return
        argspec will cause a data item to be passed to the method then updated automatically
        upon return.  The other benefit is changes can be made to the dbus service or the
        user's code regarding the number and purpose of the arguments to the method without
        forcing refactoring of the user's code. Last, by using a dictionary instead of object
        attributes to name arguments, related groups of arguments can be kept in one place
        at arm's length from the method, akin to a 'structure' in other programming languages.
        This can ease some database and other disk read/write issues.

_        Note: If even one argument specification sets the dictionary style, the entire argument_
        _list changes from the default list to the dictionary style._

        
1. Attribute Style:

        If the argspec dictionary has the pair:

`        { '_attributename' : "attribute for this argument"}`  

        Only a single class instance is passed on the python side.  The arguments
        to the dbus partner will be read from the object using the attribute
        name above to identify the appropriate dbus argument position.

        So:

`        myclassinstance.x = dbus_path_object.method(myclassinstance.a,myclassinstance.b,myclassinstance.c)`  

        becomes:

`        dbus_path_object.method(myclassinstance)`  

        Note: If even one argument specification set the '_attributename' style, the
        entire argument list changes from the default list to the attribute style.

        It is an error for _attributename and _dictkey both to appear anywhere in the
        specifications for one argument list, or within the specification of one argument.

        While, technically, this could be done for a property, the occasions to do so
        seem few as there ever is only one argument.
                
The argument naming feature, combined with passing methods and signals classes or
dictionaries instead of argument lists, makes it possible for the python
programmer to not have to remember argument order.  It's also a boost to
maintainability, since spec changes can be expressed in the translation guidance
without disturbing established code.   

Remember, all attributes of objects used in these calls that are not mentioned
        in the guidance are ignored. In that way, complex objects upon which
        many different dbus methods might offer services can use the same
        instance.

   
### **Special Note for translating Methods**
        
Only when using the "_attributename" style 
calling procedure in the guidance on BOTH the call side and the
        return side of a method call, will the same object will be populated by the
        return call as was passed to the method.  This is the default.

The idea being if the same attribute name
appears in both guidance structures associating (probably different)
argument positions to the same name, the return call value will replace
the value used on the way in. If the names differ, the return side of a method
call will add/update other attributes to that object.

Only when using the "_dictkey" style calling procedure the default is
that a NEW dictionary will be returned to hold the responses to a method call.

HOWEVER: If the pair 

`        {"_new_return_instance" : False }`  

appears in the guidance for a method call on both the call side
specification AND the return side, the dictionary or object passed
as an argument on the call side will be populated by the return values.

If the pair 

`        {"_new_return_instance" : True }`  

appears in the guidance on either the calling or returning
argument spec, the response to a method call will be a new dictionary or a 
new class with only the return values as keys / attributes respectively.
        
Of course, if using the traditional list of arguments on either side
of a method call, or not matching attribute / dict style arguments
then the _new_return_instance will be treated as False, even if
it is otherwise specified.
        
This feature has no meaning for signals or properties, since
these are ever only sending information one way per call.
        
      
### Default Values for Named Arguments

In order to duplicate the python capability of defaults in the case named
variables do not appear in a dictionary or as an attribute in the information
passed in on the python side, the argument dictionary pair 
        
`        { "_default" : <whatever> }`  
        
Will cause the missing argument to be added by pydbus with the default named in the pair as the value.
Otherwise, arguments specified in the translation but missing when used are defaulted to None (which is usually an error on the dbus). 

This is useful for maintaining the functioning of legacy code when new
arguments are added to dbus keys that older code does not supply.

## Specific Translation Capabilities

So far, almost everything has been described except the actual business of
changing the python side argument to be compatible with the dbus side,
and back.  Calling conventions, default values, and a few convenience features
one of which translates an integer that 'stands for' something into the
thing it "stands for" and back.

Described now is the actual business of deciding whether to change
a specific argument, and if so, to what and how.

### The Default Translations:

Each argument presents to the translator with an initial value, and the portion of an 'introspection string' the dbus service indicates should direct the format and nature of the argument.  [Click here for introspection string usage information](https://dbus.freedesktop.org/doc/dbus-specification.html#type-system)

_**Unless specifically stated otherwise below, the translation routines pass the data as presented along without change.**_

When the argument is a string, or a boolean, or otherwise have but one representation on both the dbus side and the python side, there is no need to provide any further detail.  However, there are the following capabilities for the other situations:

* When the argument is a list or tuple

Absent any further direction, when a list ('array' in dbus parlance) appears as an argument, or a tuple appears, the default is to pass the list or tuple with all its contents unexamined along unchanged. However, if the pair

`        { "_container" : < another entire per_arg_translation_spec > }`  

appears, this will cause the given whole new argspec translation specification to be applied to every element
of the container.  The introspection string passed along will reflect only the container contents.  The secondary argument specification is formatted exactly as is this, but any directives to do with argument format are ignored.

The resulting argument will be a container of the same
sort the argument was, in the same order.

* When the argument is a dictionary

Absent any further direction, when a dictionary appears as an argument ('array of key value pairs' in dbus parlance), the dictionary is passed along unchanged.  However, if the pair

`        { "_container" : < another entire per_arg_translation_spec > }`  

appears, the new translation specification will be applied **ONLY TO THE VALUES** of the keys in the dictionary.

If there is a translation activity to be applied to the keys of a dictionary argument, the entry

`        { "_container_keys" : < another entire per_arg_translation_spec > }`  

Will apply the named guidance to the keys of the dictionary, while applying
the "_container" to the values.  If it is not desired to translate the values
in this case, omit the "_container" entry.


 A tuple if a tuple, a list if a list, a dictionary if a dictionary.
And in the case of lists and tuples
 A tuple if a tuple, a list if a list, a dictionary if a dictionary.
And in the case of lists and tuples
Each per argument translation specification is written to handle
python arguments of any sort.  The 'TS Guidance xxx' documents
that follow set out special capabilities that can be included in a per
argument translation specification.  Such as understanding
integers not as amounts but where each value 'stands for' a
different meaning.  Or when only certain bits within an integer
"stands for" a meaning, while other bits in the same integer are
used as if integers with smaller maximum values.

Unless stated explicitly otherwise, 


The pair:

`        { "_container" : < another entire per_arg_translation_spec > }`  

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

        Arguments python->dbus can be non-container, list with #namefornumber as ('namefornumber',number),
            or dictionary.  Missing labels as keys presumed 0/False.
                  
--
     

    
 
         
 
        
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
            
          
            