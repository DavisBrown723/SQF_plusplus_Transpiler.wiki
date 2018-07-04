Unnamed scopes create a new scope in which variables can be contained within in order to prevent scope pollution.

In the following example, the variable `_x` declared within the unnamed scope, is not defined outside of the block.

    {
        var _x = 5;
    }