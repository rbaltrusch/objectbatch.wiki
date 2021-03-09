# Object composition

Object composition, meaning objects containing other objects, is achieved in objectbatch using the [*sub*](https://github.com/rbaltrusch/objectbatch/wiki#sub) keyword. For example, if we have a class A defining attributes a and b, where b is another class B (which itself defines attributes c and d), the attribute structures would look as below:

    A.a
    A.b.c
    A.b.d
	
The example above may be implemented by defining the following constructor for class A:

```batch
:public-construct --> 1:objectname
	call super %*
	call sub B b construct
	set %self%.a=0
exit /b
```

## More information

More information can be found in the [home page](https://github.com/rbaltrusch/objectbatch/wiki), the [quick start page](https://github.com/rbaltrusch/objectbatch/wiki/Quick-start) and the [examples](https://github.com/rbaltrusch/objectbatch/tree/master/examples).
