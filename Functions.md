Here is example of function define
```
function name(arg1, arg2){
	return arg1*arg2;
}
```
how you can see this function have name ``name`` and two arguments ``arg1`` and ``arg2`` this arguments is not needed you can simply call this function like ``name()`` and get back ``0`` because ``null * null`` is ``0``

but you can define the type of arguments and default value

Example with defined type
```
function name(<int>arg1, <int>arg2)
```
This is more logical because we multiply two number

Now when you call ``name("car", 5)`` you get exception like ``ValueError: can not convert 'string' to 'int'``

Example with defined value
```
function name(<int>arg1, <int>arg2 = 2)
```
Now you can call this function like this ``name(5)`` and you get back ``10`` because ``5*2`` is ``10``