You can make your own library in JavaScript and call it inside Pyr

Here example of create Library instance

`lib = new Library();`

Then you must load the library like this

`lib.load("window.js");`

This load the window.js library inside instance lib

Here is example of Library definition

```
var ApiWindow = function(pyr){
	this.pyr = pyr;
}

__WINDOW = ApiWindow;

ApiWindow.prototype = {
	_string: function(vars){
		return "<object Window>";
	}
}
```

You must set variable like your name uppercase for window.js is this `__WINDOW` there you set name of object in JavaScript

Inside your object you define method

You can call method like this

`lib.call("_string", "test");`

This call the JavaScript method _string with arguments "test" this argument get javascript function as string but when you send as argument for example function then JavaScript get the reference to function in Pyr
With argument as first argument in JavaScript(You get array arguments from Pyr) you get as second argument actual Pyr instance

You can simply return state (String, Int, Etc...)