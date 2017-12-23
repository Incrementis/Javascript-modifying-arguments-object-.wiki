# Welcome to the Javascript-modifying-arguments-object- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript">project!</a></sub>

***

It is recommended that the Javascript object [_**arguments**_](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Functions/arguments) shouldn`t be modified, because _**arguments**_ does not completely behave like an array. It is subjucted to **automatic coercion rules** which could make arguments behaviour hard to predict.

A solution to achieve a safe modification could be by using the [_**slice**_](https://github.com/Incrementis/Javascript-slicing-/wiki) method. Here follows an example:

```javascript
function anyFunction()
{
        //"Slice" converts the object "arguments" into an array
	var args = [].slice.call(arguments);
	
	//Outputs all existing arguments
	if(args.length > 0)
        {
		for(var i = 0; i < args.length; i++)
                {
			console.log(args[i]);
		}
	}
}

//Outputs "Hello", "World" and 42
anyFunction("Hello","World", 42);
```

Also this kind of modification could give the possibility to decide which areas of parameters a function is allowed to use. Her comes an another example:
```javascript

``` 

STILL IN WORK!!