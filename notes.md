data types
int
float
bool
str
range
tuple
list - mutable
dict - mutable
set - mutable
frozenset
function - mutable
NoneType

Everything with a value in Python is said to be an object. This includes primitive values like integers, floats, booleans, and strings.

However, not every object is a primitive - got lists, tuples, dictionaries, sets, ranges, functions, None/NoneType

A literal is the notation written directly in the source code to represent an object.
The result, 5, is not written directly in the source code, so it is not a literal in this expression.
When the code is executed, there are 3 integers involved:
    - integer object/value 3
    - integer object/value 2
    - resulting integer object/value 5

Integers can be as small or large  as you want, provided they fit in memory. Furthermore, integers don't get printed with scientific notation.
If you want to use scientific notation to write a large integer, you must use the int function to convert the number to an integer.

