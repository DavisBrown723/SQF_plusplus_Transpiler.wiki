# Instantiation

Objects can be instantiated by invoking a function corresponding to the class's name. The following Example will instantiate an object of class `ObjectWrappper` and assign it to `_x`.

`var _x = ObjectWrapper();`

# Set/Get Variables

Variables can be accessed and modified using the dot operator

Get object variable
`_x.containedObject`

Set object variable
`_x.containedObject = player;`

# Method Calls

Object methods can be accessed using the dot operator, and invoked similarly to normal functions.

`_x.isNull();`

# Object Deletion

In order to prevent memory leaks, objects must be deleted before their references are released. Deletion requires the use of the keyword `delete` with the right-side of the expression taking the variable containing the object instance.

`delete _x;`