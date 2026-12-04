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

print(f'{123456789:_}')       # 123_456_789
print(f'{123456789:,}')       # 123,456,789
*Can be used with floats too

List literals use square brackets []
Tuples use parentheses ()

Multi-line format for list and tuple literals:
[
    (
        'element1',
        'element2', 
    ) # The trailing comma on the last items in the list and tuple are optional and common practice
]

Mutate list: you can use indexing syntax to the left of the = in an assignment.
This is called indexed reassignment or element reassignment.
my_list[2] = 'New value'

Lists are mutable. Tuples are not.

tup[3] = 'New value'
TypeError: 'tuple' object does not support item assignment

Tuple with one element: needs comma, ex. (1,)

A range is a sequence of integers between two endpoints.

tuple(range(5))
-> (0, 1, 2, 3, 4)

tuple(range(5, 10))
-> (5, 6, 7, 8, 9)

list(range(1, 10, 2))
-> [1, 3, 5, 7, 9]

list(range(0, -5, -1))
-> [0, -1, -2, -3, -4]

Dictionaries (dict) are the most common mapping in Python.
It's a collection of key-value pairs.

my_dict = {
    'dog': 'bark',
    'cat: 'meow',
}

access: through the key in an index
my_dict['dog'] is equal to 'bark'

Key/value pairs are stored in the same order they are inserted.
However, even with this ordering, the key/value pair order can change.

dic = {}
dic['a'] = 1
dic['b'] = 2
print(dic)          # {'a': 1, 'b': 2}
del dic['a']
dic['a'] = 1
print(dic)          # {'b': 2, 'a': 1}

So we categorize dictionaries and other mappings as unordered collections; in the dictionaries, insertion order is preserved.

A set is an unordered collection of unique objects. The objects are the members of the set.
Immutable and hashable objects.
Empty sets must be created with the set constructor since {} by itself is an empty dictionary.

Exercise 1
str
bool
tuple
float
list
int
range
set
NoneType
dict

Exercise 2
names = (
    'Willy',
    'Jade', 
    'Saphira', 
    'Kid', 
    'Agatha', 
    'Gabi', 
    'Pascal', 
    'Cecilia',
    'Lua',
    'Wandinha',
)

Exercise 3
pets = {
    'Asta' : 'dog',
    'Butterscotch' : 'cat',
    'Pudding' : 'cat',
    
}

Modulo operator %: does strange things regarding negative numbers

Floating point numbers have precision issues .... If you add 0.1 and 0.2 and compare the result for equality with 0.3, they are not equal.

One way around this problem is to use math.isclose.
#
math.isclose (0.1 + 0.2, 0.3) -> True

You can also use decimal.Decimal type to make precise computations.
#
from decimal import Decimal
Decimal('0.1') + Decimal('0.2') == Decimal('0.3')
Note that you should always use strings with decimal.Decimal. You can use float values. However, you will lose the benefit of precise computation if you do.

In comparisons, uppercase alphabetic letters are considered to be *less* than lowercase alphabetic letters. Every uppercase letter is less than every lowercase letter.

float and Decimal cannot be mixed in an expression.
Decimal and Fraction cannot be mixed in an expression.

We can determine type with the type(object) function.
type(1) -> <class 'int'>

If you want just the class name, you can access the __name__ property from the result.
type(1).__name__ -> int

"type" is only one thing and it discounts the effects of inheritance.
If you want to take inheritance into account, you can use the isinstance(instance, class) function.

It's incorrect to describe dictionary keys as indexes: they are keys.

Since lists and dictionaries are mutable, they let you use the [] operator to replace elements.

Strings, ranges, tuples, and frozen sets are immutable, so they do not support using [] for updates. Sets are mutable, but don't support indexing.

An expression is something that produces a value that can be assigned to a variable , passed to a function or method, or returned by a function or a method.

A statement is an instruction that tells Python to perform an action of some kind. Unlike expressions, statements don't return values.

Some expressions are stand-alone - not part of an ordinary statement, but their return values are ignored. We consider these stand-alone expressions as both expressions and statements.

Trying to force a float to int with int() will raise a ValueError if it does not represent a valid integer.

