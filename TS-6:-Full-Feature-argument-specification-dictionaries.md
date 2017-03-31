


      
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
     