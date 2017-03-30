**Guidance:**  

Packing many meanings into a single integer evolved from concerns of memory use, communications efficiency and electrical engineering.  This relieves the python user from having to keep track of 'what a bit position means', instead dealing only with the value: the meaning. 

When mapping whole dbus integers to strings, at most one pair in an argument's guidance dictionary matches.  However, when the pair: { '_is_bitfield' : True } is included, each bit in the dbus value is, potentially, an independent flag with its own name, or part of a smaller integer, or some combination.  So, all the pairs in the guidance dictionary are evaluated, they are meant to be taken in combination. Instead of a single string as the argument on the python side, a list or tuple is expected.  That will contain all the directives to dbus or matches from dbus. When building a dbus argument, the value starts at zero, then the matches are applied.

Below are the various ways to associate the state of one or more bits with python strings or as if independent, smaller, integers.  They can be used in any combination unless stated otherwise.

{ \<number\> , 'label' }  
* From dbus: if (number & dbusvalue) == number, add 'label' to the list of matches.
* From python: if label (case insensitive) is among list to match, set to_dbus_value |= number.
* Typical use: 0x1 means "this is on", 0x2 means "that is so", 0x4 means "something else is on".

{ (\<number off\>, \<number on\> or None), 'label' }  or  
{ (\<any_on_bits\>, (\<number off\>, \<number on\> or None), 'label' } 
* From dbus: if ((any_on_bits | dbusvalue)!=0) or ((number_off & dbusvalue)==0) and ((number_on==None) or ((number_on & dbusvalue)==number_on)), then add 'label' to the list of matches.
* From python: if label (case insensitive) is among list to match, set to_dbus_value |= number_on. If number_on ==None, use 0.
* Typical use: When 'this is off' needs its own name, beyond just the absence of 'this is on' in the match list, i.e. { (0,1), 'this is on' }, { (1,0), 'this is off' }
* Also used when the presence of a zero bit voids the meaning of another, i.e.: { (0x0,0x3) , "fan high" }, { (0x1, 0x2 ) , "fan low" }, { (0x2, None ) , "power off" } so when 0x2 is off, 0x1 is a 'don't care', it can be 0 or 1 from dbus.  
* Note: If when going to dbus the 'don't care' bit needs to be a 1, then the 'todbus' and 'fromdbus' versions of the argument guidance need to be different: same labels, but with { (0x2,1), 'power off' } for the todbus side.

{ \<number\>, ('labelfor0','labelfor1', ..) }
* From dbus: In short: make a 'mini integer'. Use the 1 bits in number to define the desired bit positions in the mini-int. Collect those bits in order from the dbus value, use the smaller int result as an index to the label list, add the matching value to the list of matches. 
* To dbus: Look up the index that matches the label (case insensitive), reverse the to-dbus math to determine the on and off status of the correct bits in number, set just those bits in the dbus value to match. 
* Typical use, unpacking smaller integers from a larger one: { 0x30, ( 'heat off', 'heat low', 'heat medium', 'heat high' ) } , { 0x3, ('fan off','fan low','fan medium','fan high') } , { (0x33,0) , 'power off' } , { (0x33,0,0) , 'unit active' }  

{ (\<number off\>, \<number\>) , ('labelfor0','labelfor1', .. ) } 
* If dbusval&<number off> != 0, continue. Otherwise as above.

{ \<number\> , '#label_for_mini_int' } 
* As above, but assign the mini-int index itself to the label as if it was its own property . Convert bit(s) to zero based int.
                                        Note: bits need not be consecutive. Easiest way
                                        to have name appear whether on or off.
        { (\<number off\>, \<number\>) , '#label_for_mini_int' } --> same as above
                                        but only if dbus&\<number off\>==0.
        Note: When going to dbus, \<number off\> fields are ignored as the
        eventual value sent is a series of one or more 'or' operations starting with 0.
        When going to python, an dbus value failing the \<number off\> test which is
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
     --------------------------------------------------------------------------------------