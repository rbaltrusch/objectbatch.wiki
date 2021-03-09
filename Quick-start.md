# Quick start

1) [Class definition](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start#class-definition)
1) [Instance attributes](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start#instance-attributes)
1) [Instantiating objects](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start#instantiating-objects)
1) [Calling methods](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start#calling-methods)
    - [Passing input arguments to methods](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start#passing-input-arguments-to-methods)
1) [Deleting objects](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start#deleting-objects)
1) [Accessing attributes](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start#accessing-attributes)
    - [Writing attributes](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start#writing-attributes)
    - [Reading attributes](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start#reading-attributes)
1) [More information](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start#more-information)

## Class definition

The shortest barebones class definition in objectbatch contains a [class header](https://github.com/rbaltrusch/objectbatch/wiki/Class-header) and a [class constructor](https://github.com/rbaltrusch/objectbatch/wiki/Class-definition#constructor), as follows:
```batch
call class %*
%class%

:public-construct --> 1:objectname
    call super %*
exit /b
```

## Instance attributes

We may declare one or more instance attributes in the constructor method (*public-construct*) using the following syntax:
```batch
:public-construct --> 1:objectname
    call super %*
    set %self%.myAttr1=something
    set %self%.myAttr2=somethingelse
exit /b
```
Note that we can only declare instance attributes in the constructor **after** the *superclass* call, as this will instantiate our object by inheriting from the base [*object*](https://github.com/rbaltrusch/objectbatch/wiki#object).

## Instantiating objects

To instantiate a new object *myobj* of type *MyClass*, we may use the following syntax:
```batch
call new myClass myobj construct
```
The example above constructs a new object *myobj* of type *MyClass* and makes sure it is correctly instantiated using the [new keyword](https://github.com/rbaltrusch/objectbatch/wiki#new).

## Calling methods

To call a public method of a given class *MyClass*, for example the constructor method *construct*, for a given object *obj* we may use the following syntax:

```batch
call MyClass obj construct
```

If an object is already instantiated, we may use the # syntax below:
```batch
call # obj construct
```
The example above is a shorthand notation that exploits the *\_\_class\_\_* attribute of any object to call the correct class method.

### Passing input arguments to methods

To pass input arguments to public methods from outside the class, we may simply use the normal method call syntax and add any extra arguments, as follows:
```batch
call Class object method arg1 arg2 ...
```

## Deleting objects

To remove a given object *obj* from the batch environment, we may use the following syntax:
```batch
call clear obj
```

## Accessing attributes

### Writing attributes

To write a value to an object attribute *myAttr* for object *obj*, we may use the following syntax:
```batch
set %obj%.myAttr=2
```

### Reading attributes

To read the value of an object attribute *myAttr* for object *obj*, we may use the following syntax (using delayed expansion):
```batch
echo !%obj%.myAttr!
```

To avoid using delayed expansion, use [getattr](https://github.com/rbaltrusch/objectbatch/wiki#getattr).

## More information

More information can be found in the [home page](https://github.com/rbaltrusch/objectbatch/wiki), the [quick start page](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start) and the [examples](https://github.com/rbaltrusch/objectbatch/tree/master/examples).


