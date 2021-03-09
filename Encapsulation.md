# Encapsulation

Objectbatch supports the following [method](https://github.com/rbaltrusch/objectbatch/wiki/Methods) types:
- [public](https://github.com/rbaltrusch/objectbatch/wiki/Encapsulation#public)
- [private](https://github.com/rbaltrusch/objectbatch/wiki/Encapsulation#private)
- [static](https://github.com/rbaltrusch/objectbatch/wiki/Encapsulation#static)

## Public

A public method in objectbatch needs to be prefixed by the public method prefix *-public*. For example, to define a method myMethod in a class definition file, we may write:
```batch
:public-myMethod
    echo public method
exit /b
```

To call the method *myMethod* defined above from outside the class for a given object *obj*, we may use the following syntax:
```batch
call # obj myMethod
```

Note that we do not need to specify the *public-* prefix when calling the method outside the class, as the prefix is automatically added when executing the class header.

## Private

Private methods in objectbatch do not use the public method prefix *-public* and are thus not callable from outside the class. However, they may be called using normal batch label call syntax from within the class, e.g.:
```batch
:myPrivateMethod
    echo this is a private method
exit /b

:public-myMethod
    call :myPrivateMethod
exit /b
```

## Static

Static methods in objectbatch are public methods which do not require access to a class instance. We may use the following syntax to call a given static method *myMethod* for a given class *MyClass*:
```batch
call MyClass static myMethod
```

## More information

More information can be found in the [home page](https://github.com/rbaltrusch/objectbatch/wiki), the [quick start page](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start) and the [examples](https://github.com/rbaltrusch/objectbatch/tree/master/examples).