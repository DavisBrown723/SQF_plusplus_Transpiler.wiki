Classes in SQF++ are typically defined within their own containing file. They will need to `#include` any class files on which they inherit from.


***


## Definition
Classes can be defined using a simple format. In the following Example, class `ObjectWrapper` is defined, containing a variable `containedObject` and given a method `isNull` which checks if the contained object is null.

    class ObjectWrapper {
        var containedObject = objnull();

        function isNull() {
            return isnull(this.containedObject);
        }
    }

_Constructor and Destructor methods take on the forms of methods named `constructor` and `destructor` respectively._

## Inheritance
Classes can also inherit from an arbitrary number of parent classes

    Class A { ... }
    Class B { ... }
    Class C : A , B { ... }
