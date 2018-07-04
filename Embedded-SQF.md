SQF can be embedded very easily into SQF++ blocks.

To Declare a scope block as an SQF-block, prefix it with the `SQF` keyword. The following example will declare a function whose body is entirely written in SQF.

    function add() SQF {
        systemchat "We can place raw SQF here!";
    }