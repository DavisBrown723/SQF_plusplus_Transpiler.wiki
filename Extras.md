# Lazy Evaluation
Lazy evaluation is automatically supported in SQF++, no special-construct is needed.

In the following expression, only `5 < 10` will be evaluated.

    if (5 < 10 || 10 < 15) {
    
    }

# Copying Variables
Variables can be copied using the keyword `copy`. If used on a class instance, the copy constructor will be invoked.

    var _x = 5;
    var _y = copy _x;

# Unnamed Scopes
Unnamed scopes create a new scope in which variables can be contained within in order to prevent scope pollution.

In the following example, the variable `_x` declared within the unnamed scope, is not defined outside of the block.

    {
        var _x = 5;
    }

# Continue

When executed inside a `For` or `While` loop, the current iteration of the loop is immediately halted, and the next iteration begins.

The following example will skip the iterations of the loop where _i is greater than or equal to 4 and less than or equal to 6.

    for(var _i = 0; _i < 10; _i += 1) {
        if (_i >= 4 && _i <= 6) continue;
    }