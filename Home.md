# Welcome to the Javascript-modifying-arguments-object- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>


[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-slicing-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-save-arguments-into-a-variable-/wiki)
***

It is recommended that the Javascript object [_**arguments**_](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Functions/arguments) shouldn`t be modified, because _**arguments**_ does not completely behave like an array. It is subjucted to **automatic coercion rules** which could make a function's arguments behaviour hard to predict.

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

//Outputs: "Hello", "World" and 42
anyFunction("Hello","World", 42);
```

Also this kind of modification could give a function the possibility to decide which areas of parameters are allowed to use. Her comes an another example:
```javascript
function anyFunction(a, b, c, d)
{

	//"Slice" converts the object "arguments" into an array
	var args = [].slice.call(arguments, 2);
	
	//Outputs every argument except the first two
	if(args.length > 0)
	{
		for(var i = 0; i < args.length; i++)
		{
			console.log(args[i]);
		}
	}
}

//Outputs: 42, "is" and "the number"
anyFunction("Hello", "World", 42, "is", "the number");
``` 

## Content

The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-modifying-arguments-object-/blob/master/wiki_images/Figure1.png)

* _A:_ Selecting an ingredient, will mark it by changing its opacity. Also ingredient could be deselected by clicking it.

* _B:_ After selecting at least one ingredient, clicking on substance should change its form.

* 🅱️ utton "_RESET_" will reset all changes.

The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files(folders "**wiki_images**" and "**PaintNET**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.

The "**PaintNet**" folder contains a .pdn file which can be opened and altered with [PaintNET](https://paint-net.en.softonic.com/) for simple picture editing.