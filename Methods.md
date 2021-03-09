# Methods

## Public method

To declare a public method, such as the constructor, the method name needs to be prefixed with the prefix *-public*. For example, a public class constructor method may be defined as below:
```batch
:public-construct
    call super %*
exit /b
```

The declared public method can then be called using the following syntax for an instantiated objected *obj*:
```batch
call # obj construct
```

## Private method

To declare a private method, the method name should not start with the *-public* prefix. This means that the method can only be called from outside the class definition. For example, we may define a private method *myPrivateMethod*:
```batch
:myPrivateMethod
    echo this is a private method!
exit /b
```
This private method can not be called outside the class, but it can be called normally from inside another class method using the following syntax:
```batch
:public-somePublicMethod
    call :myPrivateMethod %*
exit  /b
```

## More information

More information can be found in the [home page](https://github.com/rbaltrusch/objectbatch/wiki), the [quick start page](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start) and the [examples](https://github.com/rbaltrusch/objectbatch/tree/master/examples).


