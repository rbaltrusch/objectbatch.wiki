Welcome to the objectbatch wiki!

This wiki is to be used as a complete reference for objectbatch object oriented concepts and their implementation and possible caveats, as well as a complete list of objectbatch inbuilt keywords, which can be used to define classes and handle their instances.

## Class definition

### class

### object

### super

### sub

## Objects

### new

The *new* keyword must be used to instantiate new objects.

It is important for two reasons to use the *new* keyword instead of just calling a class constructor right away, namely that:
1) it clears the *self* pointer, so that a new pointer can be generated for the new object instance.
1) it sets the type of the object using the magic attribute *\_\_class\_\_*.

### \#

### getattr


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

This functionality is important for object composition, as without it, every object contained in another object would provide flat, rather than nested, attribute access, with flat attribute access being undesirable. For example, if we have a class A defining attributes a and b, where b is another class B (which itself defines attributes c and d), nested and flat attribute structures would look as below:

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


