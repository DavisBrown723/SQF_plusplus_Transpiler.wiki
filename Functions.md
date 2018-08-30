Functions in SQF++ can take on two forms:
* Named Functions
* Unnamed Functions

Both forms contain a parameter list and a body.


### Return Keyword 
Functions also introduce the `return` keyword, which breaks out of the function, returning the variable on the right-side of the expression.

This method body will return the value `1 + 2`

    {
        return 1 + 2;
    }

If `return` is immediately followed by a semicolon, the function will return no value.

    {
        return;
    }

***

# Named Functions

Named functions also contain a name with which the function can be referenced by. The function below can be referenced by the variable `add`.

    function add(Number _a, Number _b) {
        return _a + _b;
    }

***

# Unnamed Functions

Unnamed functions are functions that can be assigned directly to variables. The function below is created and assigned to the variable `_add`.

    var _add = function(Number _a, Number _b) {
        return _a + _b;
    }


***

# Function Arguments

Functions must declare a parameter list in order to accept parameters from a call-source. In named functions, a parameter list follows the name of the function. In unnamed functions, the parameter list follows the `function` keyword.

A parameter list can declare an arbitrary number of arguments that may be passed to a function. Each parameter must declare an accepted type that can be passed in for the given parameter. To allow a parameter to accept multiple types, the types must be combined using `_or_` - ex: `Number_or_String_or_Array`. Parameters can also accept a default value if no argument was passed by the call-source. Invoking a function with arguments that do not match the function parameters will result in a runtime error.

Parameter Types:
* **Any:** Any type
* **Number:** Any real number
* **Bool:**     true/false
* **Array:**    Array list
* **String:**   String
* **Function:** A named or unnamed function.
* **Object:**   Object
* **Side:**     Side Object
* **Config:**   Config Entry
* **Group:**    Group Object
* **Location**  Location Object
* **Class**     Class Instance
* **Control:**  UI Control Object
* **Display:**  UI Display Object
* **Thread:**   Script ID Handle

***

# Function Invocation

Functions can be invoked by listing the variable that references the function, followed by the arguments enclosed by parenthesis. The following examples invoke the two `add` functions we declared above.

`
add(1,2);
`

`
_add(1,2);
`

***

# SQF Commands

SQF commands can be called by invoking the function variable of the same name. Here is an example for each a nular, unary, and binary command.

**Nular**: `player()`

**Unary**: `getDamage(player())`

**Binary**: `setDamage(player(), 0.5);`