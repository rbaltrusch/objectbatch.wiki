# Polymorphism

Due to batch being essentially interpreted text, polymorphism is an object-oriented feature that objectbatch gets *"for free"*, meaning that it is an in-built feature of the language.

We can, for example, define two objects *a* and *b* of two different classes and call the *update* method for both of them exploiting polymorphism:

```batch
call new Class1 obj1 construct
call new Class2 obj2 construct
for %%o in (obj1 obj2) do ( call # %%o update )
```

## More information

An example on polymorphism functionality is available [here](https://github.com/rbaltrusch/objectbatch/tree/master/examples/polymorphism).
