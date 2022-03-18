Welcome to the objectbatch wiki!

This wiki is to be used as a complete reference for objectbatch object oriented concepts and their implementation and possible caveats, as well as a complete list of objectbatch inbuilt keywords, which can be used to define classes and handle their instances.

# Object-oriented concepts

## Basic functionality:
- [Class definition](https://github.com/rbaltrusch/objectbatch/wiki/Class-definition)
- [Class instances](https://github.com/rbaltrusch/objectbatch/wiki/Class-instances)
- [Attributes](https://github.com/rbaltrusch/objectbatch/wiki/Attributes)
- [Methods](https://github.com/rbaltrusch/objectbatch/wiki/Methods)

## Extended functionality:
- [Encapsulation](https://github.com/rbaltrusch/objectbatch/wiki/Encapsulation)
- [Inheritance](https://github.com/rbaltrusch/objectbatch/wiki/Inheritance)
- [Polymorphism](https://github.com/rbaltrusch/objectbatch/wiki/Polymorphism)
- [Object composition](https://github.com/rbaltrusch/objectbatch/wiki/Object-composition)

# Keywords

1) [Class definition](https://github.com/rbaltrusch/objectbatch/wiki#class-definition)
    - [class](https://github.com/rbaltrusch/objectbatch/wiki#class)
    - [object](https://github.com/rbaltrusch/objectbatch/wiki#object)
    - [super](https://github.com/rbaltrusch/objectbatch/wiki#super)
    - [sub](https://github.com/rbaltrusch/objectbatch/wiki#sub)
1) [Objects](https://github.com/rbaltrusch/objectbatch/wiki#objects)
    - [new](https://github.com/rbaltrusch/objectbatch/wiki#new)
    - [\#](https://github.com/rbaltrusch/objectbatch/wiki#bat)
    - [getattr](https://github.com/rbaltrusch/objectbatch/wiki#getattr)
    - [clear](https://github.com/rbaltrusch/objectbatch/wiki#clear)
1) [Pointers](https://github.com/rbaltrusch/objectbatch/wiki#pointers)
    - [get_guid](https://github.com/rbaltrusch/objectbatch/wiki#get_guid)
    - [getptr](https://github.com/rbaltrusch/objectbatch/wiki#getptr)
    - [get_new_ptr](https://github.com/rbaltrusch/objectbatch/wiki#get_new_ptr)
    - [get_new_objptr](https://github.com/rbaltrusch/objectbatch/wiki#get_new_objptr)
    - [getobjptr](https://github.com/rbaltrusch/objectbatch/wiki#getobjptr)
1) [Serialization](https://github.com/rbaltrusch/objectbatch/wiki#serialization)
    - [save](https://github.com/rbaltrusch/objectbatch/wiki#save)
    - [load](https://github.com/rbaltrusch/objectbatch/wiki#load)

## Class definition

This section contains the keywords that can be used for basic and extended functionality in class definition files.

### class

This script **must** be called at the top of every class definition, as it forms the [class header](https://github.com/rbaltrusch/objectbatch/wiki/Class-header), which is required for objectbatch functionality to work as intended.

A class header may be specified as follows:
```batch
call class %*
%class%
```

### object

This is the base class which every class with no defined superclass inherits from. It contains:
- a call to [get_new_objptr](https://github.com/rbaltrusch/objectbatch/wiki#get_new_objptr), which is required to instantiate a new object
- a public method *\_\_dict\_\_*, which may be [inherited](https://github.com/rbaltrusch/objectbatch/wiki/Inheritance) by child classes.

A [class header](https://github.com/rbaltrusch/objectbatch/wiki/Class-header) with no defined super class automatically inherits from object. For example:
```batch
set __super__=
call class %*
%class%
```

### super

The *super* keyword must be used in any method inherited from the parent class. For example, a class with no defined superclass **must** call *super* in its constructor in order to call the [*object*](https://github.com/rbaltrusch/objectbatch/wiki#object) constructor, from which it automatically inherits, as below:

```batch
call class %*
%class%

:public-construct
    call super %*
exit /b
```

Note here that the *super* call **must** always pass the full argument list:
```batch
call super %*
```

### sub

The *sub* keyword needs to be used to achieve [object composition](https://github.com/rbaltrusch/objectbatch/wiki/Object-composition), with which an instance of one class can contain an attribute which contains an instance of another class. For example, the class *myClass* defines an instance attribute *b*, which contains an instance of class *myClass2*, as in the following class constructor for *myClass*:
```batch
::myClass class constructor

:public-construct
    call super %*
    call sub myClass2 b construct
    call %self%.a=1
exit /b 0
```

If instances of *myClass2* have attributes b and c, if we define an instance *obj* of *myClass*, it would have the following attribute structure:

    obj.a
    obj.b.b
    obj.b.c

## Objects

### new

The *new* keyword must be used to instantiate new objects.

It is important for two reasons to use the *new* keyword instead of just calling a class constructor right away, namely that:
1) it clears the *self* pointer, so that a new pointer can be generated for the new object instance.
1) it sets the type of the object using the magic attribute *\_\_class\_\_*.

For example, to instantiate a new object obj of type myClass:
```batch
call new myClass obj construct
```

### \#.bat

The *\#* keyword is a utility script that can be used to call methods without specifying the class name, as below:
```batch
::instead of calling myClass.myMethod for the class instance obj this way...
call myClass obj myMethod

::we can use the # syntax, as below
call # obj myMethod
```

As it also clears the *self* pointer, this should be the preferred method to call methods, as it is more robust and concise than the alternative. However, hard-coding a class name could be used to call a method from one class on objects of two different, but similar classes, which may be useful in some cases.

### getattr

The *getattr* keyword is a utility script that can be used to extract the value of an instance attribute without using delayed expansion, as this is not always practical to do. It writes the value of the attribute into a variable called *attr*. For example, we can extract attribute *myAttr* from object *obj* by using:
```batch
call getattr obj myAttr
echo %attr%
```

The alternative using delayed expansion would have been:
```batch
echo !%obj%.myAttr!
```

### clear

The *clear* keyword can be used to remove an object, including all its attributes and pointer variable, from the environment. For example, to clear an object *a* of class *B*:
```batch
call new B a construct
call clear a
```

If we assume that class *B* defines instance attributes *c* and *d* and that the instantiated pointer variable a is equal to $123, then we would delete:
- the object pointer (a)
- the object attributes ($123.c and $123.d)

## Pointers

The [pointer](https://github.com/rbaltrusch/objectbatch/wiki/Pointers) scripts are not required when using objectbatch as intended for its object-oriented capabilities. Nonetheless, as pointers are essentially just normal batch variables (due to batch lacking any type of memory access interface), it can be useful to understand what the objectbatch pointers are, as described in the [pointers wiki page](https://github.com/rbaltrusch/objectbatch/wiki/Pointers).

The pointer scripts are used in the objectbatch code to correctly handle defined classes and are included in this wiki for reference only, such that any existing objectbatch functionality can be understood, modified or extended by interested developers. If you would like to contribute to the objectbatch functionality, please visit the [contribution guidelines](https://github.com/rbaltrusch/objectbatch/blob/master/CONTRIBUTING.md).

### get_guid

Generates a unique, random number based on the current time, which is used to create unique pointer names.

### get_new_ptr

Generates a new pointer based on a unique number and stores it under the provided variable name. For example:
```batch
call get_new_ptr self
::self is equal to something like $193340304202
```

### getptr

Extracts the value from a variable that is being pointed to at an arbitrary depth. For example:
```batch
set self=$123
set $123=$234
set $234=hello
set depth=3
call getptr self rv %depth%
::returns rv, which is equal to hello
```

### get_new_objptr

This is a thin wrapper around get_new_ptr, with the only difference being that a new pointer is in fact only created if the specified pointer is not already a defined variable.
```batch
set self=$123
call get_new_objptr self
::self is still equal to $123

::clear self and try again
set self=
call get_new_objptr self
::self is now equal to a new pointer
```

This functionality is important for inheritance in objectbatch, as without it, every class that is inherited from would have its own attributes pointing to a different pointer, i.e. the attributes would not end up in the same object.

### getobjptr

This is a thin wrapper around getptr, with the only difference being that the value of the variable that is being pointed to is only extracted if the return value variable name specified is not already a defined variable.
```batch
set ptr=$234
set self=$123
call objptr ptr self 1
::self is still equal to $123

::clear self and try again
set self=
call objptr ptr self 1
::self is now equal to $234
```

This functionality is important for [object composition](https://github.com/rbaltrusch/objectbatch/wiki/Object-composition), as without it, every object contained in another object would provide flat, rather than nested, attribute access, with flat attribute access being undesirable. For example, if we have a class A defining attributes a and b, where b is another class B (which itself defines attributes c and d), nested and flat attribute structures would look as below:

Nested (desirable):

    A.a
    A.b.c
    A.b.d

Flat (undesirable):

    A.a
    A.b
    A.c
    A.d

## Serialization

This can be used similar to json serialization to save all object contents to a file, or to load them back from a file into the batch environment.

### save

```batch
::get a new pointer and define two attributes a and b dynamically
call get_new_ptr self
set %self%.a=1
set %self%.b=2

::save object pointed to by self to a file called serialized.txt
call save serialized.txt %self%
```

### load

This is similar to json deserialization, by which an object can be loaded from a file back into the batch environment. For example, we can read the file *serialized.txt* and load the object stored in it by calling:
```batch
call load serialized.txt
```

An optional second argument "delete" may be specified to delete the specified file after loading its contents, as below:
```batch
call load serialized.txt "delete"
```


