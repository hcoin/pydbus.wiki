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
        
        