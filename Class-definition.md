# Class definition

A class definition in objectbatch consists of the [class header](https://github.com/rbaltrusch/objectbatch/wiki/Class-header), which contains the code required for the objectbatch class functionality, and [class methods](https://github.com/rbaltrusch/objectbatch/wiki/Methods), which includes the constructor method that can be used to define instance attributes.

## Class header

The bare class header is specified as below:
```batch
call class %*
%class%
```

## Superclass

An optional superclass may be specified before the class header to [inherit](https://github.com/rbaltrusch/objectbatch/wiki/Inheritance) from that superclass. If no superclass is specified, the class automatically inherits from [*object*](https://github.com/rbaltrusch/objectbatch/wiki#object). For example, to inherit from *myClass2*, we may add the following line before the class header:
```batch
set __super__=myClass2
```

## Constructor

Finally, the constructor and other methods may be defined. The constructor **must** be a public method. The bare public constructor method with no attributes specified is as follows:
```batch
:public-construct
	call super %*
exit /b
```
Note the call to [*super*](https://github.com/rbaltrusch/objectbatch/wiki#super) inside the *construct* method, which calls the constructor of the direct superclass. Note that this is required even for classes that only inherit from *object*, as the object constructor needs to be inherited.

## Full class

Using the example code snippets above, a full class definition that inherits from *myClass2*, specifies one instance attribute *a*, and defines the public method *\_\_dict\_\_* may look like this:
```batch
set __super__=myClass2
call class %*
%class%

:public-__dict__ --> 1:objectname
	call super %*
exit /b

:public-construct --> 1:objectname
	call super %*
	set %self%.a=0
exit /b
```

## More information

More information can be found in the [home page](https://github.com/rbaltrusch/objectbatch/wiki), the [quick start page](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start) and the [examples](https://github.com/rbaltrusch/objectbatch/tree/master/examples).
